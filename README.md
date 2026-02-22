# Inventory Management System with Blockchain

## Description

JavaFX inventory management application integrated with blockchain technology. This project implements a DAO–Service–Controller architecture with a modern user interface and blockchain integration via Ganache and Web3j.

---

## Architecture

### Project Structure

```
src/main/java/fr/inventory/
├── dao/                    # Data access layer
│   ├── ProductDAO.java
│   ├── ProductDAOImpl.java
│   ├── TransactionDAO.java
│   └── TransactionDAOImpl.java
├── service/                # Business logic layer
│   ├── ProductService.java
│   └── TransactionService.java
├── controller/             # JavaFX controllers
│   ├── MainController.java
│   ├── DashboardController.java
│   ├── ProductController.java
│   ├── TransactionController.java
│   └── BlockchainController.java
├── model/                  # Data models
│   ├── Product.java
│   ├── Transaction.java
│   └── TransactionType.java
├── blockchain/             # Blockchain services
│   └── BlockchainService.java
├── utils/                  # Utilities
│   └── DatabaseUtils.java
└── view/                   # FXML views
    ├── main.fxml
    ├── dashboard.fxml
    ├── products.fxml
    ├── transactions.fxml
    └── blockchain.fxml
```

---

## Technologies Used

* **Java 21** – Programming language
* **JavaFX** – User interface
* **Web3j** – Ethereum blockchain integration
* **H2 Database** – In-memory database
* **Maven** – Dependency management
* **Ganache** – Local Ethereum blockchain
* **Solidity** – Smart contracts

---

## Installation and Setup

### Prerequisites

* Java 21 or higher
* Maven 3.6+
* Ganache CLI or Ganache GUI

### Installation Steps

1. **Clone the project**

```bash
git clone https://github.com/00xtrkh/BlockChainApp.git
cd BlockChainApp
```

2. **Install dependencies**

```bash
mvn clean install
```

3. **Configure Ganache**

* Download Ganache: [https://trufflesuite.com/ganache/](https://trufflesuite.com/ganache/)
* Create a new workspace
* Configure the RPC server at `http://127.0.0.1:7545`
* Note the private keys of the generated accounts

4. **Generate contract wrappers**

```bash
mvn web3j:generate-sources
```

5. **Run the application**

```bash
mvn javafx:run
```

---

## Usage

### 1. Startup

* Launch Ganache first
* Start the JavaFX application
* The main interface appears with the navigation sidebar

### 2. Blockchain Configuration

* Go to the **Blockchain** tab
* Click **Connect** to establish a connection with Ganache
* Deploy the smart contract using **Deploy Contract**
* Verify that the status changes to “Connected”

### 3. Product Management

* Go to **Products**
* Add products with name, description, initial stock, minimum stock, and price
* Edit or deactivate existing products
* Use the search feature to filter products

### 4. Transaction Management

* Go to **Transactions**
* Create new transactions (IN, OUT, TRANSFER)
* Transactions are automatically synchronized on the blockchain
* Filter by type, user, or synchronization status

### 5. Dashboard

* View real-time statistics
* Monitor low-stock products
* Track recent transactions
* Manage system alerts

---

## Features

### Product Management

* Full CRUD
* Search and filtering
* Stock management with low-stock alerts
* Product activation/deactivation
* Data validation

### Transaction Management

* Stock movement recording (IN/OUT/TRANSFER)
* Full traceability with timestamp
* Automatic blockchain synchronization
* Blockchain transaction verification
* Advanced filtering

### Blockchain Integration

* Ganache connection
* Automatic smart contract deployment
* Data synchronization
* Integrity verification
* Ethereum account management

### User Interface

* Modern and intuitive design
* Tab-based navigation
* Interactive data tables
* Visual status indicators
* Responsive design

---

## Database

### Structure

```sql
-- Products table
products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    current_stock BIGINT DEFAULT 0,
    min_stock BIGINT DEFAULT 0,
    price DECIMAL(10,2) DEFAULT 0.00,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Transactions table
transactions (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product_id BIGINT NOT NULL,
    quantity BIGINT NOT NULL,
    transaction_type VARCHAR(20) NOT NULL,
    description TEXT,
    user_name VARCHAR(100),
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    blockchain_tx_hash VARCHAR(255),
    synced_to_blockchain BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### Sample Data

The application automatically initializes sample data:

* 5 demo products (laptops, mice, keyboards, etc.)
* Various stock levels, with some products in low stock

---

## Smart Contract

### Contract Features

```solidity
contract InventoryContract {
    // Structures
    struct Product { ... }
    struct Transaction { ... }

    // Main functions
    function addProduct(...) external onlyOwner returns (uint256);
    function recordTransaction(...) external returns (uint256);
    function updateProductStock(...) external onlyOwner;
    function getProduct(uint256) external view returns (...);
    function getTransaction(uint256) external view returns (...);
}
```

### Events

* `ProductAdded` – Emitted when a product is added
* `TransactionRecorded` – Emitted when a transaction is recorded
* `StockUpdated` – Emitted when stock is updated

---

## Security

* **Authentication**: Ethereum account management
* **Authorization**: Access control via the `onlyOwner` modifier
* **Validation**: Server-side and smart contract validation
* **Integrity**: All transactions are immutable on the blockchain
* **Traceability**: Complete and verifiable history

---

## Tests

### Run Tests

```bash
mvn test
```

### Included Tests

* DAO unit tests
* Service integration tests
* Model validation tests
* Blockchain connection tests

---

## License

This project is developed for educational purposes. All rights reserved.

**Developed by dezy and 00xtrkh using Java and JavaFX**

