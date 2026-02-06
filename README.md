# didactic-carnival

# app.py
from flask import Flask, request, render_template, redirect
import sqlite3
import requests
from bs4 import BeautifulSoup
import smtplib
from threading import Thread
import time

app = Flask(__name__)
DB = 'products.db'

# ---------- Database setup ----------
def init_db():
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS products
                 (id INTEGER PRIMARY KEY, name TEXT, url TEXT, target_price REAL)''')
    c.execute('''CREATE TABLE IF NOT EXISTS subscribers
                 (id INTEGER PRIMARY KEY, email TEXT)''')
    conn.commit()
    conn.close()

# ---------- Price checking ----------
def check_prices():
    while True:
        conn = sqlite3.connect(DB)
        c = conn.cursor()
        c.execute("SELECT * FROM products")
        products = c.fetchall()
        c.execute("SELECT email FROM subscribers")
        subscribers = [row[0] for row in c.fetchall()]
        conn.close()

        for product in products:
            prod_id, name, url, target_price = product
            headers = {"User-Agent": "Your user-agent here"}
            response = requests.get(url, headers=headers)
            soup = BeautifulSoup(response.content, 'html.parser')
            price_text = soup.find(id="priceblock_ourprice").get_text()
            price = float(price_text.replace("$", "").replace(",", ""))
            
            if price < target_price:
                for email in subscribers:
                    send_email(email, name, price, url)
        time.sleep(43200)  # check every 12 hours

def send_email(to_email, product, price, url):
    EMAIL = "youremail@gmail.com"
    PASSWORD = "yourpassword"
    subject = f"Price Drop Alert: {product}"
    body = f"The price is now ${price}.\nCheck the link: {url}"
    message = f"Subject: {subject}\n\n{body}"
    
    with smtplib.SMTP('smtp.gmail.com', 587) as server:
        server.starttls()
        server.login(EMAIL, PASSWORD)
        server.sendmail(EMAIL, to_email, message)
    print(f"Email sent to {to_email} for {product}!")

# ---------- Web routes ----------
@app.route('/')
def index():
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute("SELECT * FROM products")
    products = c.fetchall()
    conn.close()
    return render_template('index.html', products=products)

@app.route('/add_product', methods=['POST'])
def add_product():
    name = request.form['name']
    url = request.form['url']
    target_price = float(request.form['target_price'])
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute("INSERT INTO products (name, url, target_price) VALUES (?, ?, ?)", (name, url, target_price))
    conn.commit()
    conn.close()
    return redirect('/')

@app.route('/subscribe', methods=['POST'])
def subscribe():
    email = request.form['email']
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute("INSERT INTO subscribers (email) VALUES (?)", (email,))
    conn.commit()
    conn.close()
    return redirect('/')

if __name__ == "__main__":
    init_db()
    # Start the price-checking thread
    Thread(target=check_prices, daemon=True).start()
    app.run(debug=True)
