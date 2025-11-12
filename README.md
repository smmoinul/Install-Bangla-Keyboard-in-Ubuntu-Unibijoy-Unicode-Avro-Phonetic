# 🇧🇩 Install Bangla Keyboard in Ubuntu (Unijoy / Avro)

Easily install **Bangla typing keyboards** in Ubuntu — either **Unijoy (UniBijoy)** or **Avro Phonetic**.  
Both methods are tested and work perfectly on **Ubuntu 24.04 LTS** and newer.

---

🧩 Method 1: Install Unijoy / UniBijoy Keyboard

Step 1: Open Terminal
Press **Ctrl + Alt + T** to open the Terminal.

Step 2: Run the following command

bash: 
  sudo apt install ibus-m17n m17n-db ibus-gtk m17n-contrib

📝 Note:
If you get an error like E: Package ‘m17n-contrib’ has no installation candidate,
then remove m17n-contrib from the command and retry.

Step 3: Check if Unijoy is installed

bash: 
  sudo dpkg -L m17n-db | grep unijoy

If you see any files listed, Unijoy is installed successfully.

Step 4: Start ibus-daemon

bash: 
  ibus-daemon -xdr

Step 5: Add Unijoy layout
  Go to Settings → Text Entry
  Click ( + ) → Search “unijoy”
  Select Bengali (unijoy (m17n))
  Click Add

For Ubuntu 24.04 LTS
  Open Settings → Region & Language
  Click + → … (Other) → Bengali (unijoy (m17n))
  Click Add

Use Super + Space to switch layouts.

🧩 Method 2: Install Avro Phonetic Keyboard

Step 1: Open Terminal
Press Ctrl + Alt + T

Step 2: Install ibus-avro

bash: 
  sudo apt install ibus-avro
  
Step 3: Add Avro to Input Sources
  Open Settings → Region & Language
  Click +
  Search Avro
  Select Avro Phonetic (ibus-avro)
  Click Add

Step 4: Switch Keyboard Layout
Use Super + Space to switch between English ↔ Avro.

Step 5: Type Bangla
ami valo achi → আমি ভালো আছি

Tips
Restart ibus if needed:

bash: 
  ibus restart

Restart system if Avro doesn’t appear

Use Unicode fonts for clear Bangla display


💻 Repository Info
Repository: Install Bangla Keyboard in Ubuntu (Unijoy & Avro)
Author: @smmoinul
