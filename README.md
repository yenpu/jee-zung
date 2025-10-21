# Personal Accounting Web Application

A modern, responsive personal accounting web application built with Vue 3 and Tailwind CSS.

## Features

- **Transaction Management**: Add, edit, and delete income and expense transactions
- **Category System**: Organize transactions with predefined categories
- **Real-time Balance**: View your current balance, total income, and total expenses
- **Filtering**: Filter transactions by type (income/expense) and category
- **Data Persistence**: Automatic saving to browser's localStorage
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Modern UI**: Clean and intuitive interface with Tailwind CSS

## Categories

### Income
- Salary
- Freelance
- Investment
- Other

### Expenses
- Food & Dining
- Transport
- Utilities
- Entertainment
- Shopping
- Health
- Other

## Tech Stack

- **Vue 3**: Progressive JavaScript framework with Composition API
- **Vite**: Next-generation frontend tooling
- **Tailwind CSS v4**: Utility-first CSS framework
- **LocalStorage**: Browser-based data persistence

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd jee-zung
```

2. Install dependencies
```bash
npm install
```

3. Start the development server
```bash
npm run dev
```

4. Open your browser and navigate to the URL shown in the terminal (typically `http://localhost:5173`)

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build locally

## Usage

1. **Add a Transaction**: Click the "+ Add Transaction" button in the header
2. **Fill in Details**: Select type (income/expense), category, amount, date, and description
3. **Save**: Click "Add Transaction" to save
4. **Edit**: Click "Edit" button on any transaction in the list
5. **Delete**: Click "Delete" button and confirm to remove a transaction
6. **Filter**: Use the filter dropdowns to view specific types or categories

## Project Structure

```
jee-zung/
├── src/
│   ├── components/
│   │   ├── Summary.vue          # Balance and totals display
│   │   ├── TransactionForm.vue  # Add/edit transaction form
│   │   └── TransactionList.vue  # Transaction table
│   ├── App.vue                  # Main application component
│   ├── main.js                  # Application entry point
│   └── style.css                # Global styles and Tailwind imports
├── index.html                   # HTML template
├── package.json                 # Dependencies and scripts
├── postcss.config.js           # PostCSS configuration
├── tailwind.config.js          # Tailwind CSS configuration
└── vite.config.js              # Vite configuration
```

## Data Storage

All transaction data is stored locally in your browser's localStorage. This means:
- Data persists across browser sessions
- Data is private to your browser
- No backend server required
- Clearing browser data will delete transactions

## Browser Compatibility

This application works on all modern browsers that support:
- ES6+ JavaScript
- CSS Grid and Flexbox
- LocalStorage API

## License

MIT

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
