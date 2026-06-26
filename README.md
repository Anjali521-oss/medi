const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');
const path = require('path');
const fs = require('fs');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 5000;
const MONGODB_URI = process.env.MONGODB_URI || 'mongodb://localhost:27017/medicare';

// Middleware
app.use(cors());
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

// MongoDB Connection
let dbConnected = false;

const fallbackMedicines = [
  { id: 1, name: "Paracetamol", description: "Fever", price: 25, uses: "Reduces fever and pain" },
  { id: 2, name: "Cough Syrup", description: "Cough", price: 120, uses: "Relief from dry and wet cough" },
  { id: 3, name: "Cold Tablet", description: "Cold", price: 40, uses: "Common cold relief" },
  { id: 4, name: "Antacid", description: "Acidity", price: 60, uses: "Relief from acidity and heartburn" },
  { id: 5, name: "ORS", description: "Dehydration", price: 20, uses: "Rehydration solution" },
  { id: 6, name: "Allergy", description: "Allergy", price: 80, uses: "Allergy relief" },
  { id: 7, name: "Antibiotic", description: "Infection", price: 150, uses: "Treatment for bacterial infections" },
  { id: 8, name: "Vitamin C", description: "Immunity", price: 100, uses: "Boosts immunity" },
  { id: 9, name: "Diabetes", description: "Sugar", price: 200, uses: "Blood sugar management" },
  { id: 10, name: "BP Tablet", description: "Blood Pressure", price: 180, uses: "Blood pressure management" }
];

let fallbackOrders = [];
let fallbackMedicineNextId = 11;
let fallbackOrderCounter = 1000;

mongoose.connect(MONGODB_URI, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
})
.then(() => {
  dbConnected = true;
  console.log('✅ MongoDB Connected');
})
.catch(err => {
  dbConnected = false;
  console.log('❌ MongoDB Connection Error:', err.message);
  console.log('⚠️ Fallback mode enabled: using local in-memory data');
});

// ====== SCHEMAS & MODELS ======

// Medicine Schema
const medicineSchema = new mongoose.Schema({
  name: String,
  description: String,
  price: Number,
  uses: String,
  image: String,
  createdAt: { type: Date, default: Date.now }
});

const Medicine = mongoose.model('Medicine', medicineSchema);

// Order Schema
const orderSchema = new mongoose.Schema({
  orderId: { type: Number, unique: true },
  cart: Array,
  total: Number,
  address: String,
  status: { type: String, default: 'Confirmed' },
  deliveryTime: String,
  orderDate: { type: Date, default: Date.now }
});

const Order = mongoose.model('Order', orderSchema);

// Order Counter
let orderCounter = 1000;

// ====== ROUTES ======

// 1. Get all medicines
app.get('/api/medicines', async (req, res) => {
  try {
    const medicines = dbConnected ? await Medicine.find() : fallbackMedicines;
    res.json({
      success: true,
      data: medicines
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 2. Search medicines
app.get('/api/medicines/search', async (req, res) => {
  try {
    const query = req.query.q ? req.query.q.toLowerCase() : '';
    
    if (!query) {
      const medicines = dbConnected ? await Medicine.find() : fallbackMedicines;
      return res.json({
        success: true,
        data: medicines
      });
    }

    const filtered = dbConnected ? await Medicine.find({
      $or: [
        { name: { $regex: query, $options: 'i' } },
        { description: { $regex: query, $options: 'i' } }
      ]
    }) : fallbackMedicines.filter(med =>
      med.name.toLowerCase().includes(query) || med.description.toLowerCase().includes(query)
    );

    res.json({
      success: true,
      data: filtered
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 3. Get medicine by ID
app.get('/api/medicines/:id', async (req, res) => {
  try {
    let medicine;
    if (dbConnected) {
      medicine = await Medicine.findById(req.params.id);
    } else {
      medicine = fallbackMedicines.find(med => med.id === parseInt(req.params.id));
    }
    
    if (!medicine) {
      return res.status(404).json({
        success: false,
        message: "Medicine not found"
      });
    }

    res.json({
      success: true,
      data: medicine
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 4. Add medicine (Admin)
app.post('/api/medicines', async (req, res) => {
  try {
    if (dbConnected) {
      const newMedicine = new Medicine(req.body);
      await newMedicine.save();
      return res.json({
        success: true,
        message: "Medicine added successfully",
        data: newMedicine
      });
    }

    const newMedicine = { id: fallbackMedicineNextId++, ...req.body };
    fallbackMedicines.push(newMedicine);
    res.json({
      success: true,
      message: "Medicine added successfully (fallback mode)",
      data: newMedicine
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 5. Checkout - Place Order
app.post('/api/checkout', async (req, res) => {
  try {
    const { cart, total, address } = req.body;

    if (!cart || cart.length === 0) {
      return res.status(400).json({
        success: false,
        message: "Cart is empty"
      });
    }

    if (dbConnected) {
      const newOrder = new Order({
        orderId: ++orderCounter,
        cart,
        total,
        address: address || "Not provided",
        status: "Confirmed",
        deliveryTime: "10 minutes"
      });

      await newOrder.save();

      return res.json({
        success: true,
        message: "Order placed successfully",
        order: {
          orderId: newOrder.orderId,
          total,
          deliveryTime: "10 minutes",
          status: "Confirmed"
        }
      });
    }

    const newOrder = {
      orderId: ++fallbackOrderCounter,
      cart,
      total,
      address: address || "Not provided",
      status: "Confirmed",
      deliveryTime: "10 minutes",
      orderDate: new Date()
    };

    fallbackOrders.push(newOrder);

    res.json({
      success: true,
      message: "Order placed successfully (fallback mode)",
      order: {
        orderId: newOrder.orderId,
        total,
        deliveryTime: "10 minutes",
        status: "Confirmed"
      }
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 6. Get all orders
app.get('/api/orders', async (req, res) => {
  try {
    const orders = dbConnected ? await Order.find() : fallbackOrders;
    res.json({
      success: true,
      data: orders
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 7. Get order by ID
app.get('/api/orders/:orderId', async (req, res) => {
  try {
    const order = dbConnected ? await Order.findOne({ orderId: parseInt(req.params.orderId) }) : fallbackOrders.find(o => o.orderId === parseInt(req.params.orderId));

    if (!order) {
      return res.status(404).json({
        success: false,
        message: "Order not found"
      });
    }

    res.json({
      success: true,
      data: order
    });
  } catch (err) {
    res.status(500).json({ success: false, error: err.message });
  }
});

// 8. Health check
app.get('/api/health', (req, res) => {
  res.json({
    success: true,
    message: "Medicare Backend is running!",
    mongodb: dbConnected ? "Connected" : "Disconnected",
    mode: dbConnected ? "mongo" : "fallback"
  });
});

// Code viewer endpoints
app.get('/code', (req, res) => {
  // List core files to expose
  const files = [
    'server.js',
    'package.json',
    'README.md',
    '.env',
    'public/index.html'
  ];

  const existing = files.filter(f => fs.existsSync(path.join(__dirname, f)));

  let html = '<!doctype html><html><head><meta charset="utf-8"><title>Project Code</title></head><body>';
  html += '<h1>Medicare Backend - Project Code</h1>';
  html += '<ul>';
  existing.forEach(f => {
    html += `<li><a href="/code/file/${encodeURIComponent(f)}">${f}</a></li>`;
  });
  html += '</ul>';
  html += '<p>To download files, right-click the link and choose "Save link as..."</p>';
  html += '</body></html>';
  res.setHeader('Content-Type', 'text/html; charset=utf-8');
  res.send(html);
});

app.get('/code/file/:name', (req, res) => {
  const name = req.params.name;
  if (name.includes('..')) return res.status(400).send('Invalid filename');

  const filePath = path.join(__dirname, decodeURIComponent(name));
  if (!fs.existsSync(filePath)) return res.status(404).send('File not found');

  res.setHeader('Content-Type', 'text/plain; charset=utf-8');
  const stream = fs.createReadStream(filePath, { encoding: 'utf8' });
  stream.pipe(res);
});

// Root route serves the frontend page
app.get('/', (req, res) => {
  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

// 404 Handler
app.use((req, res) => {
  if (req.path.startsWith('/api/')) {
    return res.status(404).json({
      success: false,
      message: "Route not found"
    });
  }

  res.sendFile(path.join(__dirname, 'public', 'index.html'));
});

// Initialize default medicines on startup
async function initializeMedicines() {
  try {
    const count = await Medicine.countDocuments();
    if (count === 0) {
      const defaultMedicines = [
        { name: "Paracetamol", description: "Fever", price: 25, uses: "Reduces fever and pain" },
        { name: "Cough Syrup", description: "Cough", price: 120, uses: "Relief from dry and wet cough" },
        { name: "Cold Tablet", description: "Cold", price: 40, uses: "Common cold relief" },
        { name: "Antacid", description: "Acidity", price: 60, uses: "Relief from acidity and heartburn" },
        { name: "ORS", description: "Dehydration", price: 20, uses: "Rehydration solution" },
        { name: "Allergy", description: "Allergy", price: 80, uses: "Allergy relief" },
        { name: "Antibiotic", description: "Infection", price: 150, uses: "Treatment for bacterial infections" },
        { name: "Vitamin C", description: "Immunity", price: 100, uses: "Boosts immunity" },
        { name: "Diabetes", description: "Sugar", price: 200, uses: "Blood sugar management" },
        { name: "BP Tablet", description: "Blood Pressure", price: 180, uses: "Blood pressure management" }
      ];
      await Medicine.insertMany(defaultMedicines);
      console.log('✅ Default medicines inserted');
    }
  } catch (err) {
    console.log('Error initializing medicines:', err);
  }
}

// Start server
app.listen(PORT, () => {
  initializeMedicines();
  console.log(`\n🏥 Medicare Backend running on http://localhost:${PORT}`);
  console.log(`📍 Health check: http://localhost:${PORT}/api/health\n`);
});
