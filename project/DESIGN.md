# Library Management System — Comprehensive Database & System Design (`design.md`)

## 1. Project Overview & Scope
The **Library Management System** database design provides a structured relational foundation for managing a modern library's catalog, patron accounts, circulation activity, and overdue fine tracking. Rather than keeping records in disconnected spreadsheets or manual logs, this schema enforces relational integrity across core library workflows so librarians and application services can reliably query availability, track member standing, and audit financial penalties.

The system covers seven core entities grouped into three functional domains:
* **Catalog Management (`authors`, `genres`, `books`):** Stores biographical/reference metadata for authors, categorizes books by genre, and tracks individual book records including titles, publication years, 13-character ISBNs, and descriptions.
* **Patron Management (`members`):** Stores member contact details, residential addresses, and lifecycle status (`Active`, `Inactive`, `Suspended`, `Pending`) used to govern borrowing eligibility.
* **Circulation & Penalties (`loans`, `reservations`, `fines`):** Records book checkouts, due dates, return dates, reservation requests and statuses (`Active`, `Canceled`, `Completed`), and fine amounts with payment states (`Pending`, `Paid`).

### Project Walkthrough Video
* **Video URL:** `[https://youtu.be/AAYOFz7VHOU?si=w3qoZ8GT4trUB7FZ]` *(Replace this placeholder with your demo, ERD walkthrough, or defense video link before submission.)*

---

## 2. Entity-Relationship Architecture
The database follows a normalized relational structure using surrogate primary keys (`id INT AUTO_INCREMENT`) and explicit foreign key relationships to prevent orphaned records and inconsistent data:
* **Authors to Books (One-to-Many):** One author (`authors.id`) can be associated with many books (`books.author_id`), allowing queries by author and consistent author naming.
* **Genres to Books (One-to-Many):** One genre (`genres.id`) categorizes many books (`books.genre`), supporting genre-based filtering and catalog organization.
* **Members to Loans (One-to-Many):** One member (`members.id`) can borrow multiple books over time (`loans.member_id`), creating a historical circulation log.
* **Books to Loans (One-to-Many):** One book (`books.id`) can appear across multiple loan records over its lifetime (`loans.book_id`). When `return_date` is `NULL`, the loan represents a currently active checkout.
* **Members & Books to Reservations (One-to-Many each):** Members (`members.id`) place reservations (`reservations.member_id`) for specific books (`reservations.book_id`) on a given `reservation_date`, tracked via `status` (`Active`, `Canceled`, `Completed`).
* **Loans to Fines (One-to-Many / Conditional):** A fine (`fines.loan_id`) links back to a specific loan (`loans.id`) to record late or penalty charges (`amount`) and whether they have been settled (`payment_status`: `Pending` or `Paid`).

---

## 3. Functional Requirements
To support day-to-day library operations and final project grading criteria, the database and surrounding application layer must support the following capabilities:
1. **Catalog CRUD & Search:** Insert, update, delete, and retrieve `authors`, `genres`, and `books`. Support filtering books by author, genre, ISBN, title/name, and current loan availability.
2. **Availability Verification:** Determine whether a book is currently available to borrow by checking whether it has an active loan (`return_date IS NULL`) and accounting for active reservations (`status = 'Active'`).
3. **Member Registration & Status Control:** Register new members with unique email and phone identifiers and manage account states (`Active`, `Inactive`, `Suspended`, `Pending`).
4. **Loan Lifecycle Management:** Record checkouts (`loan_date`, `due_date`) and returns (`return_date`), identify overdue loans where `due_date < CURRENT_DATE` (or `CURDATE()`) and `return_date IS NULL`, and allow authorized updates to due dates when extensions are granted.
5. **Reservation Tracking:** Create reservations with `reservation_date` and transition `status` cleanly between `Active`, `Canceled`, and `Completed` as requests are fulfilled or withdrawn.
6. **Fine Generation & Payment Tracking:** Record fines tied to `loan_id` with monetary precision (`DECIMAL(18,2)`) and update `payment_status` from `Pending` to `Paid` upon settlement.

---

## 4. Detailed Schema Specification

### 4.1 `authors`
Stores information about book authors.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique identifier for each author.
* `name` (`VARCHAR(255)`, `NOT NULL`): Author's full name.
* `birth_date` (`YEAR`, nullable): Four-digit birth year of the author.
* `nationality` (`VARCHAR(64)`, nullable): Country or nationality of origin.

### 4.2 `genres`
Stores categories or genres used to classify books.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique identifier for each genre.
* `name` (`VARCHAR(64)`, `NOT NULL`, `UNIQUE`): Genre label (e.g., Fiction, Science, History).
* `description` (`TEXT`, nullable): Detailed description of the genre scope.

### 4.3 `books`
Stores catalog entries for books in the library.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique identifier for each book record.
* `name` (`VARCHAR(255)`, `NOT NULL`): Title of the book.
* `author_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> authors(id)`): References the primary author of the book.
* `publication_date` (`YEAR`, nullable): Four-digit publication year (aligned with `YEAR` storage rather than full calendar dates).
* `isbn` (`CHAR(13)`, `NOT NULL`, `UNIQUE`): Standardized 13-character ISBN identifier.
* `genre` (`INT`, `NOT NULL`, `FOREIGN KEY -> genres(id)`): References the book's assigned genre.
* `description` (`TEXT`, nullable): Summary or synopsis of the book.

### 4.4 `members`
Stores registered library patrons and their current account status.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique identifier for each member.
* `name` (`VARCHAR(255)`, `NOT NULL`): Full name of the member.
* `email` (`VARCHAR(255)`, `NOT NULL`, `UNIQUE`): Member email address for notices and account identification.
* `phone` (`VARCHAR(20)`, `NOT NULL`, `UNIQUE`): Member telephone number.
* `address` (`VARCHAR(255)`, nullable): Mailing or street address.
* `member_status` (`ENUM('Active', 'Inactive', 'Suspended', 'Pending')`, `NOT NULL`, `DEFAULT 'Pending'`): Controls account standing and eligibility.

### 4.5 `loans`
Stores borrowing transactions between members and books.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique loan identifier.
* `book_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> books(id)`): Book being borrowed.
* `member_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> members(id)`): Member borrowing the book.
* `loan_date` (`DATE`, `NOT NULL`): Date the book was checked out.
* `due_date` (`DATE`, `NOT NULL`): Deadline by which the book should be returned.
* `return_date` (`DATE`, nullable): Actual return date; remains `NULL` while the loan is open/active.

### 4.6 `reservations`
Stores book hold/reservation requests placed by members.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique reservation identifier.
* `book_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> books(id)`): Reserved book.
* `member_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> members(id)`): Member who placed the reservation.
* `reservation_date` (`DATE`, `NOT NULL`): Date the reservation was created.
* `status` (`ENUM('Active', 'Canceled', 'Completed')`, `NOT NULL`, `DEFAULT 'Active'`): Current state of the reservation.

### 4.7 `fines`
Stores financial fines associated with loan records.
* `id` (`INT`, `AUTO_INCREMENT`, `PRIMARY KEY`): Unique fine identifier.
* `loan_id` (`INT`, `NOT NULL`, `FOREIGN KEY -> loans(id)`): Associated loan transaction.
* `amount` (`DECIMAL(18,2)`, `NOT NULL`): Fine amount using exact decimal arithmetic to avoid floating-point rounding errors.
* `payment_status` (`ENUM('Pending', 'Paid')`, `NOT NULL`, `DEFAULT 'Pending'`): Tracks whether the fine has been paid.

---

## 5. Core Workflows & Business Rules
1. **Checking Out a Book:** Confirm the member exists and has `member_status = 'Active'`, verify the book is not already on an unreturned loan (`return_date IS NULL`), insert a `loans` row with `loan_date` and `due_date`, and leave `return_date` as `NULL`.
2. **Returning a Book & Assessing Fines:** Set `loans.return_date` to the return date. If `return_date > due_date`, create a corresponding `fines` record with `payment_status = 'Pending'` and the calculated penalty `amount`.
3. **Reserving a Book:** Insert a `reservations` record with `reservation_date` and `status = 'Active'`. Update `status` to `'Completed'` when fulfilled or `'Canceled'` if canceled by the member or staff.
4. **Safe Deletion & Referential Integrity:** Because foreign keys connect `books` and `members` to `loans` and `reservations`, deleting a book or member with existing historical records will be blocked unless child records are handled or soft-deleted/deactivated (such as setting `member_status = 'Inactive'`).

---

## 6. Indexing, Data Integrity & Future Enhancements
* **Indexes:** Foreign key columns (`author_id`, `genre`, `book_id`, `member_id`, `loan_id`) and `books.isbn` are indexed to speed up joins, availability checks, and lookups while keeping index names aligned with their indexed columns.
* **Constraints:** `NOT NULL` and `UNIQUE` constraints (`books.isbn`, `genres.name`, `members.email`, `members.phone`) prevent incomplete or duplicate records, while `DECIMAL(18,2)` ensures accurate monetary values.
* **Future Enhancements:** If the system expands beyond a single-copy-per-title model or single-author books, future iterations can introduce a `book_copies` table for individual physical copies, a `book_authors` junction table for co-authored works, and application/trigger-level checks for overlapping reservations.
```[cite: 1, 2, 3, 4]
