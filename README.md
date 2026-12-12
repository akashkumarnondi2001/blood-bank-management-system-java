# 🩸 Blood Bank & Donation Management System (Java Swing GUI)

A desktop **Blood Bank Management System** built in **Java** using **Java Swing** (Apache NetBeans GUI Builder) and relational database connectivity. Designed with separate workflows for blood donors and recipients/purchasers, the application streamlines donor registration, blood group availability searches, donation logs, and blood request/purchase history.

---

### ✨ Core Modules & Screens

* **`Blood_Donation_System.java` & `start_page.java`:** Application entry point and welcome screen routing users to Donor or Purchaser portals.
* **Donor Portal:**
  * **`Donor_reg.java`:** Register new blood donors with personal details, contact information, and blood group classification.
  * **`Donor_account.java`:** Donor login and profile dashboard for managing donor account details.
  * **`Donor_history.java`:** Track past blood donations, dates, and volume records.
* **Recipient / Purchaser Portal:**
  * **`Purchaser_reg.java` & `Purchaser_account.java`:** Register and authenticate hospitals or recipients requesting blood units.
  * **`search_donor.java`:** Search available registered donors filtered by blood group and location.
  * **`Purchase_History.java`:** View past blood requests, fulfillment logs, and transaction records.

---

### 🛠️ Tech Stack & Tools

* **Language:** Java (JDK 8+)
* **GUI Framework:** Java Swing / AWT (built with Apache NetBeans `.form` GUI Designer)
* **Database Connectivity:** JDBC (`java.sql`) *(ensure your MySQL/database driver `.jar` is added to project libraries)*

---

### 📂 Project Structure

```text
src/blood_donation_system/
├── Blood_Donation_System.java      # Main application entry point
├── start_page.java / .form         # Welcome & portal selection screen
├── Donor_reg.java / .form          # Donor registration form
├── Donor_account.java / .form      # Donor profile & login dashboard
├── Donor_history.java / .form      # Blood donation history log
├── Purchaser_reg.java / .form      # Recipient/purchaser registration
├── Purchaser_account.java / .form  # Recipient/purchaser dashboard
├── search_donor.java / .form       # Blood group donor search interface
├── Purchase_History.java / .form   # Blood request/purchase history log
└── *.png / *.jpg                   # UI icons and banner assets
```

---

### 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Open in an IDE:**
   * Open the project folder in **Apache NetBeans IDE** (recommended so `.form` GUI layouts render visually) or **IntelliJ IDEA / Eclipse**.
3. **Configure Database (if applicable):**
   * Add your **JDBC Connector `.jar`** (e.g., `mysql-connector-j`) to the project's **Libraries** and update your database connection credentials in the source code.
4. **Launch the App:**
   * Run **`Blood_Donation_System.java`** (or `start_page.java`).
