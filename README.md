import React, { useState, useEffect } from "react";

// Accessible & User-Friendly E-Commerce UI (Single-file React component)
// - TailwindCSS assumed available
// - Exports default App component
// - Mocked data, language & currency toggles, dyslexic-friendly mode, TTS, guided checkout

export default function App() {
  // UI State
  const [products] = useState(getMockProducts());
  const [query, setQuery] = useState("");
  const [selectedProduct, setSelectedProduct] = useState(null);
  const [cart, setCart] = useState([]);
  const [language, setLanguage] = useState(detectBrowserLanguage());
  const [currency, setCurrency] = useState(detectBrowserCurrency());
  const [currencyRates] = useState({ USD: 1, PKR: 280, EUR: 0.93 }); // mocked rates
  const [dyslexicMode, setDyslexicMode] = useState(false);
  const [ttsOn, setTtsOn] = useState(false);
  const [showCheckout, setShowCheckout] = useState(false);
  const [guidedStep, setGuidedStep] = useState(0); // for step-by-step checkout guidance

  useEffect(() => {
    // read page title when ttsOn toggled
    if (ttsOn) speakText("Welcome to Accessible Shop. Use the search box to find products.");
  }, [ttsOn]);

  function addToCart(product) {
    setCart((c) => {
      const existing = c.find((i) => i.id === product.id);
      if (existing) return c.map((i) => (i.id === product.id ? { ...i, qty: i.qty + 1 } : i));
      return [...c, { ...product, qty: 1 }];
    });
    speakText(`${product.name} added to cart`);
  }

  function removeFromCart(id) {
    setCart((c) => c.filter((i) => i.id !== id));
  }

  function changeQty(id, qty) {
    setCart((c) => c.map((i) => (i.id === id ? { ...i, qty } : i)));
  }

  function translated(textObj) {
    // textObj: { en: '...', ur: '...' }
    return textObj[language] || textObj.en || "";
  }

  function convertPrice(usd) {
    const rate = currencyRates[currency] || 1;
    return (usd * rate).toFixed(2) + ` ${currency}`;
  }

  function startGuidedCheckout() {
    setShowCheckout(true);
    setGuidedStep(1);
    speakText("Starting guided checkout. I will guide you step by step.");
  }

  return (
    <div className={`min-h-screen bg-gray-50 ${dyslexicMode ? "font-sans" : "font-sans"}`}>
      <header className="bg-white shadow">
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex items-center justify-between">
          <div className="flex items-center gap-4">
            <img src="/assets/logo.png" alt="Logo" className="h-10 w-10 rounded" />
            <div>
              <h1 className="text-2xl font-semibold">Accessible Shop</h1>
              <p className="text-sm text-gray-500">Easy shopping for everyone</p>
            </div>
          </div>

          <div className="flex items-center gap-4">
            <select
              aria-label="Choose language"
              value={language}
              onChange={(e) => setLanguage(e.target.value)}
              className="border rounded px-2 py-1"
            >
              <option value="en">English</option>
              <option value="ur">اردو</option>
              <option value="es">Español</option>
              <option value="fr">Français</option>
            </select>

            <select
              aria-label="Choose currency"
              value={currency}
              onChange={(e) => setCurrency(e.target.value)}
              className="border rounded px-2 py-1"
            >
              <option value="USD">USD</option>
              <option value="PKR">PKR</option>
              <option value="EUR">EUR</option>
            </select>

            <button
              onClick={() => setDyslexicMode((s) => !s)}
              className="bg-blue-600 text-white px-3 py-1 rounded"
              aria-pressed={dyslexicMode}
            >
              {dyslexicMode ? "Dyslexic Mode On" : "Dyslexic Mode"}
            </button>

            <button
              onClick={() => setTtsOn((s) => !s)}
              className="bg-green-600 text-white px-3 py-1 rounded"
            >
              {ttsOn ? "Stop Voice" : "Voice Assist"}
            </button>

            <button
              onClick={() => setShowCheckout(true)}
              className="bg-indigo-600 text-white px-3 py-1 rounded"
            >
              Cart ({cart.reduce((a, b) => a + b.qty, 0)})
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        <section className="grid grid-cols-1 lg:grid-cols-4 gap-6">
          <div className="lg:col-span-3">
            <div className="bg-white p-4 rounded shadow">
              <div className="flex items-center gap-3">
                <input
                  aria-label="Search products"
                  value={query}
                  onChange={(e) => setQuery(e.target.value)}
                  placeholder={translated({ en: "Search products...", ur: "مصنوعات تلاش کریں..." })}
                  className="flex-1 border rounded px-3 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-400"
                />
                <button
                  onClick={() => speakText(`Searching for ${query}`)}
                  className="px-4 py-2 bg-gray-200 rounded"
                >
                  {translated({ en: "Speak", ur: "بولیں" })}
                </button>
              </div>
            </div>

            <div className="mt-4 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
              {products
                .filter((p) => p.name.toLowerCase().includes(query.toLowerCase()) || query === "")
                .map((p) => (
                  <article
                    key={p.id}
                    className="bg-white p-4 rounded shadow hover:shadow-md transition cursor-pointer"
                    onClick={() => setSelectedProduct(p)}
                    role="button"
                    tabIndex={0}
                    onKeyDown={(e) => e.key === "Enter" && setSelectedProduct(p)}
                  >
                    <img src={p.image} alt={p.name} className="w-full h-44 object-cover rounded" />
                    <h3 className="mt-2 text-lg font-medium">{translated(p.nameObj)}</h3>
                    <p className="text-sm text-gray-600">{translated(p.shortDesc)}</p>
                    <div className="mt-3 flex items-center justify-between">
                      <div className="text-lg font-semibold">{convertPrice(p.priceUSD)}</div>
                      <button
                        onClick={(e) => {
                          e.stopPropagation();
                          addToCart(p);
                        }}
                        className="bg-indigo-600 text-white px-3 py-1 rounded"
                      >
                        {translated({ en: "Add", ur: "شامل کریں" })}
                      </button>
                    </div>
                  </article>
                ))}
            </div>
          </div>

          <aside className="bg-white p-4 rounded shadow">
            <h2 className="text-lg font-semibold">{translated({ en: "Quick Guide", ur: "جلدی رہنمائی" })}</h2>
            <ol className="mt-2 list-decimal list-inside text-sm text-gray-700">
              <li>{translated({ en: "Search or browse products", ur: "مصنوعات تلاش یا براؤز کریں" })}</li>
              <li>{translated({ en: "Add to cart", ur: "ٹری میں شامل کریں" })}</li>
              <li>{translated({ en: "Click Cart then Checkout", ur: "کارٹ پھر چیک آؤٹ پر کلک کریں" })}</li>
            </ol>

            <div className="mt-4">
              <h3 className="font-medium">{translated({ en: "Your Cart", ur: "آپ کی ٹوکری" })}</h3>
              <ul className="mt-2 space-y-2">
                {cart.length === 0 && <li className="text-sm text-gray-500">{translated({ en: "Cart is empty", ur: "ٹوکری خالی ہے" })}</li>}
                {cart.map((c) => (
                  <li key={c.id} className="flex items-center justify-between">
                    <div>
                      <div className="font-medium">{translated(c.nameObj)}</div>
                      <div className="text-sm text-gray-500">{convertPrice(c.priceUSD)} x {c.qty}</div>
                    </div>
                    <div className="flex items-center gap-2">
                      <input
                        aria-label={`Quantity for ${c.name}`}
                        type="number"
                        min={1}
                        value={c.qty}
                        onChange={(e) => changeQty(c.id, parseInt(e.target.value || 1))}
                        className="w-16 border rounded px-2 py-1"
                      />
                      <button onClick={() => removeFromCart(c.id)} className="text-red-600">{translated({ en: "Remove", ur: "ہٹا دیں" })}</button>
                    </div>
                  </li>
                ))}
              </ul>

              <div className="mt-4 border-t pt-3">
                <div className="flex items-center justify-between">
                  <div className="font-medium">{translated({ en: "Total", ur: "کل" })}</div>
                  <div className="font-semibold">{convertPrice(cart.reduce((s, i) => s + i.priceUSD * i.qty, 0))}</div>
                </div>
                <div className="mt-3">
                  <button onClick={startGuidedCheckout} className="w-full bg-green-600 text-white px-3 py-2 rounded">{translated({ en: "Guided Checkout", ur: "رہنمائی کے ساتھ چیک آؤٹ" })}</button>
                </div>
              </div>
            </div>
          </aside>
        </section>

        {/* Product Modal */}
        {selectedProduct && (
          <div className="fixed inset-0 bg-black bg-opacity-40 flex items-center justify-center p-4">
            <div className="bg-white w-full max-w-3xl rounded shadow p-6">
              <div className="flex gap-6">
                <img src={selectedProduct.image} alt={selectedProduct.name} className="w-56 h-40 object-cover rounded" />
                <div className="flex-1">
                  <h3 className="text-2xl font-semibold">{translated(selectedProduct.nameObj)}</h3>
                  <p className="text-gray-600 mt-2">{translated(selectedProduct.longDesc)}</p>

                  <div className="mt-4 flex items-center gap-4">
                    <div className="text-xl font-bold">{convertPrice(selectedProduct.priceUSD)}</div>
                    <button onClick={() => addToCart(selectedProduct)} className="bg-indigo-600 text-white px-4 py-2 rounded">{translated({ en: "Add to Cart", ur: "کارٹ میں شامل کریں" })}</button>
                    <button onClick={() => speakText(translated(selectedProduct.longDesc))} className="bg-gray-200 px-3 py-1 rounded">{translated({ en: "Read aloud", ur: "زور سے پڑھیں" })}</button>
                  </div>
                </div>
                <div>
                  <button onClick={() => setSelectedProduct(null)} className="text-gray-500">Close</button>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Checkout Drawer */}
        {showCheckout && (
          <div className="fixed right-0 top-0 h-full w-full lg:w-1/3 bg-white shadow-lg p-6 overflow-auto">
            <button onClick={() => { setShowCheckout(false); setGuidedStep(0); }} className="text-gray-500">Close</button>
            <h2 className="text-2xl font-semibold mt-2">{translated({ en: "Checkout", ur: "چیک آؤٹ" })}</h2>

            {/* Guided simplified checkout flow for non-technical users */}
            {guidedStep > 0 ? (
              <div className="mt-4">
                <StepByStep
                  step={guidedStep}
                  onNext={() => setGuidedStep((s) => Math.min(s + 1, 4))}
                  onPrev={() => setGuidedStep((s) => Math.max(s - 1, 1))}
                  onFinish={() => { setShowCheckout(false); setGuidedStep(0); speakText("Your order has been placed. Thank you."); setCart([]); }}
                  language={language}
                />
              </div>
            ) : (
              <div className="mt-4">
                <h3 className="font-medium">{translated({ en: "Items", ur: "اشیاء" })}</h3>
                <ul className="mt-2 space-y-2">
                  {cart.map((c) => (
                    <li key={c.id} className="flex items-center justify-between">
                      <div>
                        <div className="font-medium">{translated(c.nameObj)}</div>
                        <div className="text-sm text-gray-500">{convertPrice(c.priceUSD)} x {c.qty}</div>
                      </div>
                      <div className="font-semibold">{convertPrice(c.priceUSD * c.qty)}</div>
                    </li>
                  ))}
                </ul>

                <div className="mt-4">
                  <div className="flex items-center justify-between font-medium">
                    <div>{translated({ en: "Total", ur: "کل" })}</div>
                    <div>{convertPrice(cart.reduce((s, i) => s + i.priceUSD * i.qty, 0))}</div>
                  </div>
                  <div className="mt-4 grid grid-cols-1 gap-2">
                    <button onClick={() => setGuidedStep(1)} className="w-full bg-green-600 text-white px-4 py-2 rounded">{translated({ en: "Start Guided Checkout", ur: "رہنمائی شروع کریں" })}</button>
                    <button onClick={() => { /* quick checkout logic placeholder */ speakText("Quick checkout not implemented in demo."); }} className="w-full bg-indigo-600 text-white px-4 py-2 rounded">{translated({ en: "Quick Checkout", ur: "فوری چیک آؤٹ" })}</button>
                  </div>
                </div>
              </div>
            )}
          </div>
        )}
      </main>

      <footer className="bg-white border-t mt-8">
        <div className="max-w-6xl mx-auto px-4 py-6 text-sm text-gray-600">© {new Date().getFullYear()} Accessible Shop. Designed for inclusivity.</div>
      </footer>
    </div>
  );
}

// ----------------------- Helper components & functions -----------------------

function StepByStep({ step, onNext, onPrev, onFinish, language }) {
  // Very simple guided flow with step labels
  const steps = [
    { id: 1, title: { en: "Confirm items", ur: "اشیاء کی تصدیق" } },
    { id: 2, title: { en: "Enter address", ur: "پتہ درج کریں" } },
    { id: 3, title: { en: "Choose payment", ur: "ادائیگی منتخب کریں" } },
    { id: 4, title: { en: "Review & Place Order", ur: "جائزہ اور آرڈر دیں" } },
  ];
  const cur = steps.find((s) => s.id === step) || steps[0];
  return (
    <div>
      <h3 className="text-xl font-semibold">{cur.title[language] || cur.title.en}</h3>
      <div className="mt-4">
        <p className="text-sm text-gray-700">{getGuidedText(step, language)}</p>
        <div className="mt-4 flex gap-2">
          {step > 1 && <button onClick={onPrev} className="px-4 py-2 border rounded">Back</button>}
          {step < 4 && <button onClick={onNext} className="px-4 py-2 bg-green-600 text-white rounded">Next</button>}
          {step === 4 && <button onClick={onFinish} className="px-4 py-2 bg-indigo-600 text-white rounded">Place Order</button>}
        </div>
      </div>
    </div>
  );
}

function getGuidedText(step, language) {
  const messages = {
    1: { en: "Please check your cart items and quantities.", ur: "براہ کرم اپنے کارٹ کی اشیاء اور مقدار چیک کریں۔" },
    2: { en: "Enter your full delivery address. We'll guide you to type each part.", ur: "اپنا مکمل پتے درج کریں۔ ہم آپ کی رہنمائی کریں گے۔" },
    3: { en: "Choose a simple payment method (Cash on Delivery or Card).", ur: "سادہ ادائیگی کا طریقہ منتخب کریں (COD یا کارڈ)۔" },
    4: { en: "Review everything carefully, then place your order.", ur: "تمام چیزوں کا جائزہ لیں، پھر آرڈر دیں۔" },
  };
  return (messages[step] && (messages[step][language] || messages[step].en)) || "";
}

function speakText(text) {
  if (!('speechSynthesis' in window)) return;
  const ut = new SpeechSynthesisUtterance(text);
  window.speechSynthesis.cancel();
  window.speechSynthesis.speak(ut);
}

function detectBrowserLanguage() {
  const lang = (navigator.language || 'en').slice(0, 2);
  if (['en', 'ur', 'es', 'fr'].includes(lang)) return lang;
  return 'en';
}

function detectBrowserCurrency() {
  // naive detection - improvement: use IP geolocation on backend
  const region = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC';
  if (region.includes('Asia') || region.includes('Karachi')) return 'PKR';
  return 'USD';
}

function getMockProducts() {
  return [
    {
      id: 1,
      name: 'Comfort Headphones',
      nameObj: { en: 'Comfort Headphones', ur: 'کومفرٹ ہیڈفون' },
      shortDesc: { en: 'Lightweight, noise-isolating', ur: 'ہلکا، شور کم کرنے والا' },
      longDesc: { en: 'High-quality headphones with long battery life.', ur: 'ہائی کوالٹی ہیڈفون، طویل بیٹری لائف کے ساتھ۔' },
      priceUSD: 29.99,
      image: 'https://images.unsplash.com/photo-1518444022559-5a6d7f9d4b8d?auto=format&fit=crop&w=800&q=60'
    },
    {
      id: 2,
      name: 'Everyday Backpack',
      nameObj: { en: 'Everyday Backpack', ur: 'روز مرہ کا بیگ' },
      shortDesc: { en: 'Water-resistant with laptop pocket.', ur: 'واٹر-رزسٹنٹ، لیپ ٹاپ جیب کے ساتھ' },
      longDesc: { en: 'Durable backpack suitable for daily use and travel.', ur: 'روزانہ استعمال اور سفر کے لیے موزوں بیگ۔' },
      priceUSD: 45.0,
      image: 'https://images.unsplash.com/photo-1520975911735-2c7c17b361d7?auto=format&fit=crop&w=800&q=60'
    },
    {
      id: 3,
      name: 'Ergo Wireless Mouse',
      nameObj: { en: 'Ergo Wireless Mouse', ur: 'ارگو وائرلیس ماؤس' },
      shortDesc: { en: 'Ergonomic design for comfort.', ur: 'آرام کے لیے ارگونومک ڈیزائن' },
      longDesc: { en: 'Comfortable mouse to reduce wrist strain during long work sessions.', ur: 'طویل کام کے دوران کلائی پر بوجھ کم کرنے والا ماؤس۔' },
      priceUSD: 19.5,
      image: 'https://images.unsplash.com/photo-1587825140708-3d8de6c8b3a5?auto=format&fit=crop&w=800&q=60'
    }
  ];
}
