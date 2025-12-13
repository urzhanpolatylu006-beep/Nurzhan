import SwiftUI
import Foundation

// MARK: - 1. Модельдер (Деректер Құрылымдары)

// Рейс Моделі
struct Flight: Identifiable, Hashable {
    let id = UUID()
    let flightNumber: String
    let departureCity: String
    let arrivalCity: String
    let departureDate: Date
    let price: Double
    let duration: TimeInterval
    let airline: String
    
    // UI-ға арналған форматтау
    var formattedPrice: String {
        let formatter = NumberFormatter()
        formatter.numberStyle = .currency
        formatter.currencyCode = "USD"
        return formatter.string(from: NSNumber(value: price)) ?? ""
    }
}

// Жолаушы Моделі
struct Passenger: Identifiable {
    let id = UUID()
    var firstName: String
    var lastName: String
    var email: String
    var passportNumber: String
}

// Брондау Моделі
struct Booking: Identifiable {
    let id = UUID()
    let flight: Flight
    let passengers: [Passenger]
    let bookingDate: Date
    let totalPrice: Double
}

// UI үшін Бағыт Моделі
struct Destination: Identifiable {
    let id = UUID()
    let name: String
    let imageName: String
    let description: String
}

// MARK: - 2. ViewModel (Бизнес Логикасы)

class FlightBookingViewModel: ObservableObject {
    @Published var availableFlights: [Flight] = []
    @Published var currentBookings: [Booking] = []
    @Published var isLoading: Bool = false
    @Published var errorMessage: String?
    
    // Танымал бағыттардың статикалық тізімі
    let destinations = [
        Destination(name: "Париж", imageName: "paris_image", description: "Жарық қаласы"),
        Destination(name: "Токио", imageName: "tokyo_image", description: "Жанды қала"),
    ]
    
    // Рейстерді іздеуді имитациялау
    func searchFlights(from departure: String, to arrival: String, date: Date) {
        isLoading = true
        errorMessage = nil
        
        // 1.5 секундтық "серверден жауап күту" имитациясы
        DispatchQueue.main.asyncAfter(deadline: .now() + 1.5) {
            self.isLoading = false
            
            // Іздеу нәтижесі
            let dummyFlights = [
                Flight(flightNumber: "KZ201", departureCity: "Алматы", arrivalCity: "Астана", departureDate: date, price: 150.0, duration: 7200, airline: "Air KZ"),
                Flight(flightNumber: "TR452", departureCity: "Алматы", arrivalCity: "Астана", departureDate: date.addingTimeInterval(3600*4), price: 185.50, duration: 6800, airline: "Fly Nomad"),
            ].filter { $0.departureCity.contains(departure) && $0.arrivalCity.contains(arrival) }
            
            self.availableFlights = dummyFlights
        }
    }
    
    // Брондауды жасау логикасы
    func createBooking(for flight: Flight, passengers: [Passenger]) -> Bool {
        guard !passengers.isEmpty, 
              passengers.first?.firstName.isEmpty == false else {
            errorMessage = "Жолаушылар туралы ақпаратты толық толтырыңыз."
            return false
        }
        
        // Төлем сәтті деп есептеледі
        let newBooking = Booking(
            flight: flight, 
            passengers: passengers, 
            bookingDate: Date(), 
            totalPrice: flight.price * Double(passengers.count)
        )
        
        currentBookings.append(newBooking)
        errorMessage = nil
        return true
    }
}

// MARK: - 3. Басты ContentView

struct ContentView: View {
    @StateObject var viewModel = FlightBookingViewModel() 
    
    var body: some View {
        TabView {
            // 1. Іздеу қойындысы (Search)
            FlightSearchView(viewModel: viewModel)
                .tabItem {
                    Label("Іздеу", systemImage: "magnifyingglass")
                }
            
            // 2. Брондау тарихы қойындысы (History)
            BookingHistoryView(viewModel: viewModel)
                .tabItem {
                    Label("Менің рейстерім", systemImage: "airplane.departure")
                }
        }
    }
}

// MARK: - 4. Components (UI Элементтер)

// Рейстерді Іздеу View
struct FlightSearchView: View {
    @ObservedObject var viewModel: FlightBookingViewModel
    
    @State private var departure = "Алматы"
    @State private var arrival = "Астана"
    @State private var selectedDate = Date()
    
    var body: some View {
        NavigationView {
            VStack {
                ScrollView(.vertical, showsIndicators: false) {
                    VStack(alignment: .leading, spacing: 20) {
                        
                        // Header және SearchBar
                        HeaderView()
                        SearchBarView(departure: $departure, arrival: $arrival, selectedDate: $selectedDate)
                        
                        Button("Рейстерді іздеу") {
                            viewModel.searchFlights(from: departure, to: arrival, date: selectedDate)
                        }
                        .buttonStyle(.borderedProminent)
                        .frame(maxWidth: .infinity)
                        .padding(.bottom, 10)
                        
                        Divider()
                        
                        // Нәтижелерді көрсету логикасы
                        if viewModel.isLoading {
                            ProgressView("Рейстер ізделуде...")
                        } else if !viewModel.availableFlights.isEmpty {
                            
                            Text("Табылған Рейстер")
                                .font(.title2)
                                .fontWeight(.semibold)
                            
                            List {
                                ForEach(viewModel.availableFlights, id: \.self) { flight in
                                    NavigationLink(destination: FlightBookingView(viewModel: viewModel, selectedFlight: flight)) {
                                        FlightResultRow(flight: flight)
                                    }
                                }
                            }
                            .frame(height: CGFloat(viewModel.availableFlights.count) * 70) 
                            .listStyle(.plain)
                            
                        } else {
                            // Танымал бағыттар (Егер нәтиже табылмаса)
                            DestinationListView(destinations: viewModel.destinations)
                        }
                    }
                    .padding(.horizontal)
                }
            }
            // Егер macOS-те қате берсе, төмендегі жолды алып тастаңыз
            //.navigationBarHidden(true) 
        }
    }
}

// Header View
struct HeaderView: View {
    var body: some View {
        HStack {
            VStack(alignment: .leading) {
                Text("Қош келдіңіз,")
                    .font(.caption)
                    .foregroundColor(.gray)
                Text("Пайдаланушы")
                    .font(.title)
                    .fontWeight(.bold)
            }
            Spacer()
            Image(systemName: "person.circle.fill")
                .resizable()
                .frame(width: 40, height: 40)
                .foregroundColor(.blue)
        }
        .padding(.top, 10)
    }
}

// Search Bar View
struct SearchBarView: View {
    @Binding var departure: String
    @Binding var arrival: String
    @Binding var selectedDate: Date
    
    var body: some View {
        VStack(spacing: 15) {
            HStack {
                Image(systemName: "airplane.departure")
                    .foregroundColor(.gray)
                TextField("Қайдан?", text: $departure)
                
                Image(systemName: "arrow.right.circle")
                    .foregroundColor(.blue)
                
                Image(systemName: "airplane.arrival")
                    .foregroundColor(.gray)
                TextField("Қайда?", text: $arrival)
            }
            .padding(.horizontal)

            DatePicker("Ұшу күні", selection: $selectedDate, displayedComponents: .date)
                .padding(.horizontal)
                .datePickerStyle(.field)
        }
        .padding()
        //.background(Color(.systemGray6)) // Егер macOS-те қате берсе, осыны өшіріңіз
        .background(Color.gray.opacity(0.1))
        .cornerRadius(10)
    }
}

// Рейс Нәтижесінің Жолы
struct FlightResultRow: View {
    let flight: Flight
    
    var body: some View {
        VStack(alignment: .leading) {
            Text("\(flight.departureCity) → \(flight.arrivalCity)")
                .font(.headline)
            HStack {
                Text("**Бағасы:** \(flight.formattedPrice)")
                Spacer()
                Text("**Әуе компаниясы:** \(flight.airline)")
            }
        }
    }
}

// Рейс Брондау View
struct FlightBookingView: View {
    @ObservedObject var viewModel: FlightBookingViewModel
    let selectedFlight: Flight
    @State private var passenger = Passenger(firstName: "", lastName: "", email: "", passportNumber: "")
    @Environment(\.dismiss) var dismiss
    
    var body: some View {
        VStack(spacing: 20) {
            FlightResultRow(flight: selectedFlight)
                .padding()
                .background(Color.blue.opacity(0.1))
                .cornerRadius(8)
            
            Text("👨‍💻 Жолаушы деректерін енгізу")
                .font(.headline)
            
            Form {
                TextField("Аты (First Name)", text: $passenger.firstName)
                TextField("Тегі (Last Name)", text: $passenger.lastName)
                TextField("Email", text: $passenger.email)
                TextField("Паспорт нөмірі", text: $passenger.passportNumber)
            }
            
            Button("Брондауды Растау") {
                if viewModel.createBooking(for: selectedFlight, passengers: [passenger]) {
                    dismiss()
                }
            }
            .buttonStyle(.borderedProminent)
            .disabled(passenger.firstName.isEmpty || passenger.passportNumber.isEmpty)
            
            if let error = viewModel.errorMessage {
                Text("Брондау қатесі: \(error)")
                    .foregroundColor(.red)
            }
            Spacer()
        }
        .padding()
        .navigationTitle("Брондау")
    }
}

// Брондау Тарихы View
struct BookingHistoryView: View {
    @ObservedObject var viewModel: FlightBookingViewModel
    
    var body: some View {
        NavigationView {
            List {
                if viewModel.currentBookings.isEmpty {
                    Text("Сіз әлі ешқандай рейс брондамадыңыз.")
                        .foregroundColor(.gray)
                } else {
                    ForEach(viewModel.currentBookings) { booking in
                        VStack(alignment: .leading) {
                            Text("Рейс: **\(booking.flight.flightNumber)**")
                                .font(.headline)
                            Text("Бағыты: \(booking.flight.departureCity) → \(booking.flight.arrivalCity)")
                            Text("Жалпы сома: **\(booking.totalPrice) USD**")
                        }
                    }
                }
            }
            .navigationTitle("🧾 Менің Брондауларым")
        }
    }
}

// Қосымша UI элементтері (Destination Card, List)
struct DestinationCardView: View {
    let destination: Destination
    var body: some View {
        VStack(alignment: .leading) {
            Image(systemName: "photo.fill")
                .resizable()
                .scaledToFill()
                .frame(width: 150, height: 180)
                .cornerRadius(15)
                .clipped() 
            Text(destination.name)
                .font(.headline)
        }
    }
}

struct DestinationListView: View {
    let destinations: [Destination]
    var body: some View {
        VStack(alignment: .leading) {
            Text("Танымал Бағыттар")
                .font(.title2)
                .fontWeight(.semibold)
            ScrollView(.horizontal, showsIndicators: false) {
                HStack(spacing: 15) {
                    ForEach(destinations) { destination in
                        DestinationCardView(destination: destination)
                    }
                }
            }
        }
        .padding(.top)
    }
}
