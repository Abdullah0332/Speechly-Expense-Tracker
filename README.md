# Speechly Expense Tracker

A React app for recording income and expenses through a form or by voice, with voice input handled by Speechly.

## Features

- Add a transaction with type, category, amount and date
- Voice input through a push-to-talk button, which fills in the form and can create or cancel a transaction
- Total balance, and doughnut charts of income and expenses by category
- Transaction list with delete
- Transactions saved in the browser's `localStorage`, with sample entries on first use

## Built with

- React (Create React App) with Context and `useReducer`
- Speechly React client and UI
- Chart.js with react-chartjs-2
- Material UI

## Project structure

```
src/context/              transaction state and reducer
src/useTransactions.js    totals and chart data per type
src/constants/            income and expense categories
src/components/Main       balance, form and transaction list
src/components/Details    income and expense charts
```

## Getting started

```bash
npm install
npm start
```

The development server runs at http://localhost:3000. Voice input needs microphone access and a Speechly application whose intents are `add_income`, `add_expense`, `create_transaction` and `cancel_transaction`, with the entities `amount`, `category` and `date`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `SPEECHLY_APP_ID` | ID of the Speechly application |

## Status and limitations

- Learning project from 2021. It uses older library versions.
- Create React App only passes variables that start with `REACT_APP_` to the browser code. `SPEECHLY_APP_ID` has no such prefix, so the name has to be changed in `.env` and `src/index.js` before the ID reaches the app.
- Voice input depends on the hosted Speechly service.
- Data stays in one browser. There is no backend or user account.
