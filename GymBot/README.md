🏋️ Gym Class Auto Booker (Selenium Project)

This project is a Selenium-based automation script that logs into a demo gym booking website and automatically books all Tuesday and Thursday 6:00 PM classes.

It also includes:

Retry logic for network resilience

Booking state validation

Verification of successful bookings on the "My Bookings" page

This project was built as part of a hands-on automation practice to strengthen Selenium skills and real-world error handling.

🚀 Features

✅ Automated login

✅ Filters classes by:

Day: Tuesday & Thursday

Time: 6:00 PM

✅ Automatically:

Books available classes

Joins waitlist if necessary

Skips already booked classes

✅ Retry system for unstable network behavior

✅ Post-booking verification

✅ Chrome profile persistence (keeps login session)

🛠 Tech Stack

Python 3

Selenium WebDriver

ChromeDriver

WebDriverWait & Expected Conditions

Exception handling (TimeoutException, NoSuchElementException)

📂 Project Structure
gym-auto-booker/
│
├── main.py
├── chrome_profile/   (auto-generated)
└── README.md
⚙️ Installation
1️⃣ Clone the repository
git clone https://github.com/yourusername/gym-auto-booker.git
cd gym-auto-booker
2️⃣ Install dependencies
pip install selenium
3️⃣ Download ChromeDriver

Make sure:

Google Chrome is installed

ChromeDriver version matches your Chrome version

ChromeDriver is added to your system PATH

🔐 Configuration

Inside the script, update:

ACCOUNT_EMAIL = "your_email_here"
ACCOUNT_PASSWORD = "your_password_here"

⚠️ This project uses a demo site:

https://appbrewery.github.io/gym/
▶️ How It Works
Step 1: Login (with Retry Logic)

The script:

Clicks the login button

Fills in credentials

Waits for the schedule page to load

Retries up to 7 times if timeout occurs

Step 2: Filter & Book Classes

It:

Scans all class cards

Checks day (Tue/Thu)

Checks time (6:00 PM)

Books or joins waitlist

Skips already booked classes

Each booking action is wrapped in a retry function to handle temporary failures.

Step 3: Verification

After booking, the script:

Navigates to My Bookings

Collects all booking cards

Verifies Tuesday/Thursday 6:00 PM classes

Compares expected vs actual bookings

Final output:

--- VERIFICATION RESULT ---
Expected: X bookings
Found: X bookings
✅ SUCCESS: All bookings verified!
🧠 Network Resilience

A custom retry wrapper is implemented:

def retry(func, retries=7, description=None):

This makes the script more robust against:

Slow page loads

Temporary network issues

Dynamic rendering delays

📌 Why This Project Matters

This project demonstrates:

Real-world Selenium usage

Handling dynamic elements

Explicit waits

Exception handling

Retry logic

End-to-end automation workflow

Validation after action (not just blind clicking)

It simulates real booking automation systems used in production environments.

⚠️ Important Notes

Chrome runs in non-headless mode

Browser remains open due to:

chrome_options.add_experimental_option("detach", True)

You must manually close Chrome before running the script again.