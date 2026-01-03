# ABC Appetizer Food Cafe - POS System

A complete Flutter desktop Point of Sale (POS) system for managing orders, payments, and operations.

## Features

- **Order Management**: Handle table orders, takeaways, and deliveries
- **Menu Management**: Full menu with pizzas, burgers, soups, and beverages
- **Payment Processing**: Track payments and generate receipts
- **Order History**: View past orders and reports
- **Real-time Updates**: Live order status tracking
- **Table Management**: Track table occupancy and orders
- **Dashboard**: Revenue tracking and statistics

## Getting Started

### Prerequisites

1. Install Flutter SDK (3.0.0 or higher)
2. Enable desktop support:
   ```bash
   flutter config --enable-macos-desktop
   flutter config --enable-windows-desktop
   flutter config --enable-linux-desktop
   ```

### Installation

1. Clone or navigate to the project directory
2. Install dependencies:
   ```bash
   flutter pub get
   ```

3. Run the application:
   ```bash
   # For macOS
   flutter run -d macos
   
   # For Windows
   flutter run -d windows
   
   # For Linux
   flutter run -d linux
   ```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── models/                   # Data models
│   ├── menu_item.dart
│   ├── order.dart
│   ├── order_item.dart
│   └── table.dart
├── providers/                # State management (Provider)
│   ├── menu_provider.dart
│   ├── order_provider.dart
│   └── table_provider.dart
├── screens/                  # UI screens
│   ├── dashboard_screen.dart
│   ├── new_order_screen.dart
│   ├── active_orders_screen.dart
│   ├── order_history_screen.dart
│   └── payment_screen.dart
└── services/                 # Business logic
    ├── database_service.dart
    ├── menu_service.dart
    ├── order_service.dart
    └── payment_service.dart
```

## Usage Guide

### Creating a New Order

1. Click "New Order" button or use quick actions on dashboard
2. Select order type (Table/Takeaway/Delivery)
3. Fill in required information:
   - **Table**: Select table number
   - **Takeaway/Delivery**: Enter customer name and phone
   - **Delivery**: Also enter delivery address
4. Click "Create Order"
5. Select items from menu categories
6. View order summary on the right panel
7. Click "Proceed to Payment" when ready

### Processing Payment

1. Select payment method (Cash/Card/Online)
2. Enter amount received
3. System calculates change automatically
4. Add transaction ID for card/online payments (optional)
5. Click "Process Payment"

### Managing Orders

- **Active Orders**: View all pending, preparing, and ready orders
- **Order History**: View completed orders with filters
- **Update Status**: Click on an order to update its status

## Menu Items

The system includes:
- **Pizzas**: ABC Special, Chicken Cheese Stack, Tikka, Fajita, and more
- **Burgers**: Zinger, Beef, Chicken Patty, and various combos
- **Soups**: Vegetable + Chicken, Hot & Sour
- **Tea**: Green Tea, Black Tea
- **Deals**: Various combo deals

## Database

The app uses SQLite for local data storage. All orders and payments are persisted locally.

## Notes

- The app uses `sqlite3` for desktop-compatible database operations
- The database file is stored in the app's documents directory
- All prices are in Pakistani Rupees (Rs)
- macOS desktop support is configured and ready to use

## Support

For issues or questions, please refer to the Flutter documentation or contact the development team.

