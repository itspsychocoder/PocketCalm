# Requirements Document

## Introduction

The Personal Finance Tracker is a mobile-first Expo (React Native) application that helps a single user track money flow across multiple money sources with clarity and speed. The application supports creating wallets, recording income/expense/transfer transactions, organizing transactions by category, filtering and searching transaction history, and viewing monthly analytics on a dashboard. The application is built on an existing Expo Router app with tab navigation scaffolding (`app/(tabs)`).

The design priorities are simplicity, responsiveness, and clarity of money flow. All balances and totals are derived from recorded transactions so that displayed figures always reflect the underlying transaction history.

> Note for implementation phases: This workspace uses Expo SDK 54. The exact versioned documentation at https://docs.expo.dev/versions/v54.0.0/ MUST be read before any code is written.

## Glossary

- **System**: The Personal Finance Tracker application as a whole.
- **Wallet**: A named container representing a money source (for example Cash, Bank, JazzCash) with a current balance, an optional currency, and a creation date.
- **Wallet_Manager**: The component responsible for creating, editing, deleting, and maintaining wallets and their balances.
- **Transaction**: A recorded money movement of type Income, Expense, or Transfer.
- **Transaction_Manager**: The component responsible for creating, editing, deleting, and validating transactions and applying their effects to wallet balances.
- **Income**: A transaction type that increases the balance of its source Wallet.
- **Expense**: A transaction type that decreases the balance of its source Wallet.
- **Transfer**: A transaction type that moves an amount from a source Wallet to a destination Wallet.
- **Category**: A user-assignable label used to group income and expense transactions for analytics.
- **Category_Manager**: The component responsible for creating, editing, deleting, and providing default categories.
- **Default_Category**: A category provided by the System on first use: Food, Transport, Shopping, Bills, Rent, Salary, Freelance, Entertainment, Health, Other.
- **Filter_Engine**: The component responsible for filtering and searching the transaction list.
- **Analytics_Engine**: The component responsible for computing monthly totals, breakdowns, trends, and insights.
- **Dashboard**: The primary screen summarizing current-month financial figures and analytics.
- **Net_Balance**: For a given month, total Income minus total Expense.
- **Net_Worth**: The sum of the current balances of all wallets in a single currency context.
- **Current_Month**: The calendar month containing the current date in the device local time zone.
- **PKR**: Pakistani Rupee, the default currency for a wallet when no currency is specified.

## Requirements

### Requirement 1: Wallet Creation and Management

**User Story:** As a user, I want to create and manage multiple wallets, so that I can represent my different money sources separately.

#### Acceptance Criteria

1. WHEN a user submits a wallet with a name and an initial balance, THE Wallet_Manager SHALL create a wallet recording the name, the current balance, the currency, and the creation date.
2. WHERE a user does not specify a currency for a wallet, THE Wallet_Manager SHALL set the wallet currency to PKR.
3. WHEN a user creates a wallet, THE Wallet_Manager SHALL set the creation date to the date on which the wallet is created.
4. THE Wallet_Manager SHALL allow a user to create more than one wallet.
5. WHEN a user edits a wallet name or currency, THE Wallet_Manager SHALL save the updated values to the wallet.
6. IF a user submits a wallet without a name, THEN THE Wallet_Manager SHALL reject the submission and display a validation message identifying the missing name.
7. WHEN a user requests deletion of a wallet, THE Wallet_Manager SHALL ask the user to confirm the deletion before removing the wallet.

### Requirement 2: Wallet Balance Derivation

**User Story:** As a user, I want each wallet balance to update automatically from my transactions, so that the displayed balance always matches my recorded money flow.

#### Acceptance Criteria

1. WHEN an Income transaction is recorded against a wallet, THE Wallet_Manager SHALL increase that wallet balance by the transaction amount.
2. WHEN an Expense transaction is recorded against a wallet, THE Wallet_Manager SHALL decrease that wallet balance by the transaction amount.
3. WHEN a Transfer transaction is recorded, THE Wallet_Manager SHALL decrease the source wallet balance by the transaction amount and increase the destination wallet balance by the same amount.
4. WHEN a transaction is edited, THE Wallet_Manager SHALL recompute the affected wallet balances so that each balance reflects the updated transaction.
5. WHEN a transaction is deleted, THE Wallet_Manager SHALL recompute the affected wallet balances so that each balance reflects the removal of the transaction.
6. THE Wallet_Manager SHALL compute a wallet balance as the wallet initial balance adjusted by all transactions associated with that wallet.

### Requirement 3: Transaction Recording

**User Story:** As a user, I want to record income, expense, and transfer transactions, so that I can capture every movement of my money.

#### Acceptance Criteria

1. WHEN a user submits a transaction, THE Transaction_Manager SHALL record the amount, the type, the source wallet, the date and time, and an optional description.
2. THE Transaction_Manager SHALL support exactly three transaction types: Income, Expense, and Transfer.
3. WHERE a transaction type is Income or Expense, THE Transaction_Manager SHALL associate the transaction with one category.
4. WHERE a transaction type is Transfer, THE Transaction_Manager SHALL record a destination wallet that differs from the source wallet.
5. IF a user submits a transaction with an amount that is not greater than zero, THEN THE Transaction_Manager SHALL reject the submission and display a validation message identifying the invalid amount.
6. IF a user submits a Transfer transaction with a destination wallet equal to the source wallet, THEN THE Transaction_Manager SHALL reject the submission and display a validation message identifying the conflicting wallets.
7. IF a user submits a transaction without a source wallet, THEN THE Transaction_Manager SHALL reject the submission and display a validation message identifying the missing wallet.
8. WHERE a user does not specify a date and time for a transaction, THE Transaction_Manager SHALL set the transaction date and time to the moment of submission.
9. WHEN a user edits or deletes a transaction, THE Transaction_Manager SHALL apply the change and trigger recomputation of the affected wallet balances.

### Requirement 4: Transfer Net Worth Preservation

**User Story:** As a user, I want transfers to move money between wallets without changing my total, so that my net worth stays accurate.

#### Acceptance Criteria

1. WHEN a Transfer transaction is recorded, THE System SHALL keep the Net_Worth across the source and destination wallets unchanged by the transfer.
2. WHERE a Transfer transaction occurs, THE Analytics_Engine SHALL exclude the transferred amount from monthly total Income and monthly total Expense.

### Requirement 5: Category Management

**User Story:** As a user, I want to manage categories, so that I can organize and analyze my income and expenses.

#### Acceptance Criteria

1. WHEN the System is first used, THE Category_Manager SHALL provide the Default_Category set: Food, Transport, Shopping, Bills, Rent, Salary, Freelance, Entertainment, Health, and Other.
2. WHEN a user submits a new category with a name, THE Category_Manager SHALL create the category.
3. WHEN a user edits a category name, THE Category_Manager SHALL save the updated name and reflect the change for transactions assigned to that category.
4. WHEN a user requests deletion of a category, THE Category_Manager SHALL ask the user to confirm the deletion before removing the category.
5. IF a user submits a category whose name matches an existing category name, THEN THE Category_Manager SHALL reject the submission and display a validation message identifying the duplicate name.
6. THE Category_Manager SHALL make categories available for assignment to Income and Expense transactions.

### Requirement 6: Filtering and Search

**User Story:** As a user, I want to filter and search my transactions, so that I can quickly find specific entries.

#### Acceptance Criteria

1. WHEN a user applies a wallet filter, THE Filter_Engine SHALL return only transactions associated with the selected wallet.
2. WHEN a user applies a category filter, THE Filter_Engine SHALL return only transactions assigned to the selected category.
3. WHEN a user applies a transaction type filter, THE Filter_Engine SHALL return only transactions of the selected type.
4. WHEN a user applies a date range filter, THE Filter_Engine SHALL return only transactions whose date and time fall within the selected start and end boundaries inclusive.
5. WHERE a user applies an amount range filter, THE Filter_Engine SHALL return only transactions whose amount falls within the selected minimum and maximum boundaries inclusive.
6. WHEN a user enters text in the search bar, THE Filter_Engine SHALL return transactions whose description contains the entered text, matched without case sensitivity.
7. WHEN a user applies more than one filter at the same time, THE Filter_Engine SHALL return only transactions that satisfy every applied filter.
8. WHEN a user clears all filters and search text, THE Filter_Engine SHALL return the complete transaction list.
9. THE System SHALL present a global search bar for transaction lookup.

### Requirement 7: Monthly Analytics

**User Story:** As a user, I want a dashboard with monthly analytics, so that I can understand my spending and income at a glance.

#### Acceptance Criteria

1. THE Analytics_Engine SHALL compute total Income for the Current_Month as the sum of Income transaction amounts dated within the Current_Month.
2. THE Analytics_Engine SHALL compute total Expense for the Current_Month as the sum of Expense transaction amounts dated within the Current_Month.
3. THE Analytics_Engine SHALL compute the Net_Balance for the Current_Month as total Income minus total Expense for the Current_Month.
4. THE Analytics_Engine SHALL compute a wallet-wise breakdown presenting the current balance of each wallet.
5. THE Analytics_Engine SHALL compute category-wise spending for the Current_Month as the sum of Expense transaction amounts grouped by category.
6. THE Analytics_Engine SHALL compute a monthly trend of total Income and total Expense for each of the last 6 to 12 months up to and including the Current_Month.
7. WHERE at least one Expense transaction exists in the Current_Month, THE Analytics_Engine SHALL identify the category with the highest total Expense for the Current_Month as the top spending category.
8. WHERE Expense transactions exist in both the Current_Month and the immediately preceding month, THE Analytics_Engine SHALL compute the percentage change in total Expense between the Current_Month and the preceding month.
9. IF no transactions exist for the Current_Month, THEN THE Analytics_Engine SHALL report total Income as zero, total Expense as zero, and Net_Balance as zero.

### Requirement 8: Dashboard and Navigation

**User Story:** As a user, I want a clean dashboard and clear navigation, so that I can move between core areas of the app easily.

#### Acceptance Criteria

1. THE System SHALL provide navigation to four destinations: Dashboard, Wallets, Transactions, and Analytics.
2. WHEN a user selects a navigation destination, THE System SHALL display the corresponding screen.
3. THE Dashboard SHALL present the Current_Month total Income, total Expense, and Net_Balance.
4. THE System SHALL present each wallet as a card displaying the wallet name and current balance.
5. THE System SHALL present each transaction as a card displaying the amount, type, and date.
6. THE Analytics screen SHALL present category-wise spending as a pie chart and the monthly trend as a bar chart.

### Requirement 9: Data Persistence

**User Story:** As a user, I want my data to be saved between sessions, so that my wallets, transactions, and categories are not lost when I close the app.

#### Acceptance Criteria

1. WHEN a user creates, edits, or deletes a wallet, transaction, or category, THE System SHALL persist the change to local device storage.
2. WHEN the application starts, THE System SHALL load previously persisted wallets, transactions, and categories from local device storage.
3. IF loading persisted data fails, THEN THE System SHALL display an error message describing the load failure and start with an empty data set.
