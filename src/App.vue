<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import {
  LayoutDashboard,
  ShoppingCart,
  Package,
  History,
  BarChart3,
  Search,
  Plus,
  Minus,
  Trash2,
  User,
  DollarSign,
  CreditCard,
  QrCode,
  Calendar,
  Clock,
  Printer,
  Download,
  Sun,
  Moon,
  Maximize2,
  FileText,
  CheckCircle2,
  ScanLine,
  AlertTriangle,
  FilePlus2,
  RefreshCw,
  Info
} from '@lucide/vue'

// --- WEB AUDIO API SOUND SYSTEM ---
const playBeep = (frequency = 1000, duration = 0.08, type = 'sine') => {
  try {
    const audioCtx = new (window.AudioContext || window.webkitAudioContext)()
    const oscillator = audioCtx.createOscillator()
    const gainNode = audioCtx.createGain()
    oscillator.type = type
    oscillator.frequency.value = frequency
    gainNode.gain.setValueAtTime(0.12, audioCtx.currentTime)
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration)
    oscillator.connect(gainNode)
    gainNode.connect(audioCtx.destination)
    oscillator.start()
    oscillator.stop(audioCtx.currentTime + duration)
  } catch (e) {
    console.warn("Audio Context not permitted yet", e)
  }
}

const playChaching = () => {
  playBeep(880, 0.1, 'triangle')
  setTimeout(() => {
    playBeep(1320, 0.22, 'sine')
  }, 90)
}

const playErrorSound = () => {
  playBeep(220, 0.15, 'sawtooth')
  setTimeout(() => {
    playBeep(180, 0.2, 'sawtooth')
  }, 100)
}

// --- STATE MANAGEMENT ---
const activeTab = ref('pos')
const darkTheme = ref(false)
const searchQuery = ref('')
const activeCategory = ref('Semua')

// Date & Time Live
const currentTime = ref(new Date().toLocaleTimeString('id-ID'))
const currentDate = ref(new Date().toLocaleDateString('id-ID', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' }))
let timerInterval = null

onMounted(() => {
  timerInterval = setInterval(() => {
    currentTime.value = new Date().toLocaleTimeString('id-ID')
  }, 1000)
})
onUnmounted(() => {
  clearInterval(timerInterval)
})

// Categories
const categories = ['Semua', 'Semen & Mortar', 'Besi & Baja', 'Kayu & Multiplek', 'Cat & Kimia', 'Sanitasi', 'Keramik & Granite', 'Alat Perkakas', 'Kelistrikan']

// Mock Products Catalog
const products = ref([
  { id: '899123456001', name: 'Semen Tiga Roda Portland 50kg', price: 72000, stock: 120, category: 'Semen & Mortar', unit: 'sak', icon: '🧱' },
  { id: '899123456002', name: 'Besi Beton Polos SNI 8mm (12m)', price: 48500, stock: 85, category: 'Besi & Baja', unit: 'batang', icon: '⛓️' },
  { id: '899123456003', name: 'Kayu Kaso Meranti Borne 4x6 (4m)', price: 25000, stock: 32, category: 'Kayu & Multiplek', unit: 'batang', icon: '🪵' },
  { id: '899123456004', name: 'Cat Tembok Dulux WeatherShield 5kg', price: 280000, stock: 14, category: 'Cat & Kimia', unit: 'pail', icon: '🎨' },
  { id: '899123456005', name: 'Pipa PVC Rucika AW 1/2 inch (4m)', price: 18000, stock: 5, category: 'Sanitasi', unit: 'batang', icon: '🚰' },
  { id: '899123456006', name: 'Paku Beton Galvalum 3 inch (1kg)', price: 22000, stock: 50, category: 'Alat Perkakas', unit: 'dus', icon: '🔩' },
  { id: '899123456007', name: 'Keramik Lantai Roman Granit 40x40', price: 95000, stock: 18, category: 'Keramik & Granite', unit: 'dus', icon: '🔲' },
  { id: '899123456008', name: 'Saklar Tunggal Broco Piano Premium', price: 15500, stock: 200, category: 'Kelistrikan', unit: 'pcs', icon: '⚡' },
  { id: '899123456009', name: 'Baja Ringan Kanal C C75 (6m)', price: 85000, stock: 4, category: 'Besi & Baja', unit: 'batang', icon: '📐' }
])

// Shopping Cart state
const cart = ref([])

// Custom Loose Item Quick-Add state
const customName = ref('')
const customPrice = ref(null)
const customUnit = ref('pcs')

// Checkout Dialog State
const showCheckoutModal = ref(false)
const cashReceived = ref(0)
const paymentMethod = ref('Tunai')
const customerName = ref('Umum')
const discountPercent = ref(0)
const taxPercent = ref(11) // 11% PPN standard

// New Product Form State
const showAddProductModal = ref(false)
const newProduct = ref({
  id: '',
  name: '',
  price: null,
  stock: null,
  category: 'Semen & Mortar',
  unit: 'sak',
  icon: '⚙️'
})

// Scanner Simulation State
const barcodeSimulatedInput = ref('')
const isScanningEffect = ref(false)

// Notifications system
const notification = ref({ show: false, title: '', desc: '' })
const triggerNotification = (title, desc) => {
  notification.value = { show: true, title, desc }
  setTimeout(() => {
    notification.value.show = false
  }, 4000)
}

// Completed Transactions Ledger
const transactions = ref([
  {
    id: 'TRX-20260523001',
    date: '2026-05-23T10:15:30',
    customer: 'Pak Joko (Proyek Cilandak)',
    items: [
      { name: 'Semen Tiga Roda Portland 50kg', qty: 20, price: 72000, unit: 'sak' },
      { name: 'Besi Beton Polos SNI 8mm (12m)', qty: 10, price: 48500, unit: 'batang' }
    ],
    subtotal: 1925000,
    discount: 50000,
    tax: 206250,
    total: 2081250,
    method: 'Kredit Tempo',
    status: 'Belum Lunas'
  },
  {
    id: 'TRX-20260523002',
    date: '2026-05-23T12:44:12',
    customer: 'Hadi Wijaya',
    items: [
      { name: 'Cat Tembok Dulux WeatherShield 5kg', qty: 2, price: 280000, unit: 'pail' },
      { name: 'Paku Beton Galvalum 3 inch (1kg)', qty: 3, price: 22000, unit: 'dus' }
    ],
    subtotal: 626000,
    discount: 0,
    tax: 68860,
    total: 694860,
    method: 'QRIS',
    status: 'Lunas'
  },
  {
    id: 'TRX-20260523003',
    date: '2026-05-23T14:22:05',
    customer: 'Umum',
    items: [
      { name: 'Saklar Tunggal Broco Piano Premium', qty: 5, price: 15500, unit: 'pcs' },
      { name: 'Pipa PVC Rucika AW 1/2 inch (4m)', qty: 2, price: 18000, unit: 'batang' }
    ],
    subtotal: 113500,
    discount: 0,
    tax: 12485,
    total: 125985,
    method: 'Tunai',
    status: 'Lunas'
  },
  {
    id: 'TRX-20260523004',
    date: '2026-05-23T16:05:40',
    customer: 'Surya Konstruksi',
    items: [
      { name: 'Baja Ringan Kanal C C75 (6m)', qty: 15, price: 85000, unit: 'batang' },
      { name: 'Semen Tiga Roda Portland 50kg', qty: 10, price: 72000, unit: 'sak' }
    ],
    subtotal: 1995000,
    discount: 100000,
    tax: 208450,
    total: 2103450,
    method: 'Transfer Bank',
    status: 'Lunas'
  }
])

const activeReceipt = ref(null)

// --- COMPUTED VALUES ---
const filteredProducts = computed(() => {
  return products.value.filter(product => {
    const matchesSearch = product.name.toLowerCase().includes(searchQuery.value.toLowerCase()) || 
                          product.id.includes(searchQuery.value)
    const matchesCategory = activeCategory.value === 'Semua' || product.category === activeCategory.value
    return matchesSearch && matchesCategory
  })
})

const cartSubtotal = computed(() => {
  return cart.value.reduce((acc, item) => acc + (item.price * item.qty), 0)
})

const cartDiscountAmount = computed(() => {
  return Math.round((cartSubtotal.value * discountPercent.value) / 100)
})

const cartTaxAmount = computed(() => {
  const taxable = cartSubtotal.value - cartDiscountAmount.value
  return Math.round((taxable * taxPercent.value) / 100)
})

const cartTotal = computed(() => {
  return cartSubtotal.value - cartDiscountAmount.value + cartTaxAmount.value
})

const changeDue = computed(() => {
  if (cashReceived.value <= 0) return 0
  return Math.max(0, cashReceived.value - cartTotal.value)
})

const totalTransactionsCount = computed(() => transactions.value.length)

const totalRevenueValue = computed(() => {
  return transactions.value.reduce((acc, trx) => acc + trx.total, 0)
})

const itemsSoldVolume = computed(() => {
  return transactions.value.reduce((acc, trx) => {
    const itemsCount = trx.items.reduce((sum, item) => sum + item.qty, 0)
    return acc + itemsCount
  }, 0)
})

const lowStockItemsCount = computed(() => {
  return products.value.filter(p => p.stock <= 10).length
})

// --- ACTIONS ---
const toggleTheme = () => {
  darkTheme.value = !darkTheme.value
  playBeep(900, 0.05)
  if (darkTheme.value) {
    document.body.classList.add('dark-theme')
  } else {
    document.body.classList.remove('dark-theme')
  }
}

const selectCategory = (category) => {
  activeCategory.value = category
  playBeep(700, 0.04)
}

const addToCart = (product) => {
  if (product.stock <= 0) {
    playErrorSound()
    triggerNotification("Stok Habis!", `${product.name} saat ini kosong.`)
    return
  }

  const existingItem = cart.value.find(item => item.id === product.id)
  
  if (existingItem) {
    if (existingItem.qty >= product.stock) {
      playErrorSound()
      triggerNotification("Melebihi Stok!", `Maksimum pembelian ${product.name} adalah ${product.stock} ${product.unit}.`)
      return
    }
    existingItem.qty++
  } else {
    cart.value.push({
      id: product.id,
      name: product.name,
      price: product.price,
      unit: product.unit,
      qty: 1,
      category: product.category,
      isCustom: false
    })
  }
  playBeep(1000, 0.06)
}

const decreaseQty = (itemId) => {
  const existingItem = cart.value.find(item => item.id === itemId)
  if (existingItem) {
    if (existingItem.qty > 1) {
      existingItem.qty--
      playBeep(850, 0.05)
    } else {
      removeFromCart(itemId)
    }
  }
}

const increaseQty = (itemId) => {
  const existingItem = cart.value.find(item => item.id === itemId)
  const product = products.value.find(p => p.id === itemId)
  
  if (existingItem) {
    if (!existingItem.isCustom && product && existingItem.qty >= product.stock) {
      playErrorSound()
      triggerNotification("Melebihi Stok!", `Maksimum pembelian ${product.name} adalah ${product.stock} ${product.unit}.`)
      return
    }
    existingItem.qty++
    playBeep(1000, 0.06)
  }
}

const removeFromCart = (itemId) => {
  cart.value = cart.value.filter(item => item.id !== itemId)
  playBeep(500, 0.1, 'triangle')
}

const clearCart = () => {
  if (cart.value.length === 0) return
  cart.value = []
  playBeep(400, 0.15, 'sawtooth')
  triggerNotification("Keranjang Kosong", "Semua produk dihapus dari keranjang.")
}

// Quick Add Custom Loose Item (e.g. Pasir / Batu bata bijian)
const addCustomItem = () => {
  if (!customName.value || !customPrice.value) {
    playErrorSound()
    return
  }
  
  const uniqueId = `CUSTOM-${Date.now()}`
  cart.value.push({
    id: uniqueId,
    name: customName.value,
    price: parseFloat(customPrice.value),
    unit: customUnit.value,
    qty: 1,
    category: 'Bahan Lepas',
    isCustom: true
  })
  
  // Reset
  customName.value = ''
  customPrice.value = null
  playBeep(1100, 0.08)
  triggerNotification("Item Custom Ditambahkan", "Material custom dimasukkan ke keranjang.")
}

// Simulate Scanner Trigger
const simulateBarcodeScan = () => {
  isScanningEffect.value = true
  playBeep(1400, 0.15, 'sine')
  
  setTimeout(() => {
    isScanningEffect.value = false
    // Pick a random product to scan
    const randomIndex = Math.floor(Math.random() * products.value.length)
    const product = products.value[randomIndex]
    
    addToCart(product)
    triggerNotification("Barcode Terdeteksi!", `${product.name} berhasil dipindai.`)
  }, 600)
}

// Barcode keyboard submit
const handleBarcodeSubmit = () => {
  if (!barcodeSimulatedInput.value) return
  
  const found = products.value.find(p => p.id === barcodeSimulatedInput.value)
  if (found) {
    addToCart(found)
    triggerNotification("Scan Berhasil!", `${found.name} dimasukkan.`)
    playBeep(1400, 0.08)
  } else {
    playErrorSound()
    triggerNotification("Scan Gagal", `Barcode ${barcodeSimulatedInput.value} tidak terdaftar!`)
  }
  barcodeSimulatedInput.value = ''
}

// Checkout and Save
const openCheckout = () => {
  if (cart.value.length === 0) {
    playErrorSound()
    return
  }
  playBeep(1100, 0.08)
  cashReceived.value = cartTotal.value // default to exact amount
  showCheckoutModal.value = true
}

const finalizeTransaction = () => {
  if (paymentMethod.value === 'Tunai' && cashReceived.value < cartTotal.value) {
    playErrorSound()
    triggerNotification("Tunai Kurang!", "Nominal tunai yang diterima kurang dari total belanja.")
    return
  }
  
  // Deduct Stocks
  cart.value.forEach(item => {
    const original = products.value.find(p => p.id === item.id)
    if (original && !item.isCustom) {
      original.stock = Math.max(0, original.stock - item.qty)
    }
  })
  
  const trxId = `TRX-${Date.now().toString().slice(-8)}`
  const newTrx = {
    id: trxId,
    date: new Date().toISOString(),
    customer: customerName.value || 'Umum',
    items: [...cart.value],
    subtotal: cartSubtotal.value,
    discount: cartDiscountAmount.value,
    tax: cartTaxAmount.value,
    total: cartTotal.value,
    method: paymentMethod.value,
    status: paymentMethod.value === 'Kredit Tempo' ? 'Belum Lunas' : 'Lunas'
  }
  
  transactions.value.unshift(newTrx)
  activeReceipt.value = newTrx
  
  // Reset cart & modal
  cart.value = []
  showCheckoutModal.value = false
  
  // Reset checkout params
  customerName.value = 'Umum'
  discountPercent.value = 0
  
  playChaching()
  triggerNotification("Pembayaran Sukses!", `Kode invoice ${trxId} tersimpan.`)
}

// Add New Product
const handleAddProduct = () => {
  if (!newProduct.value.id || !newProduct.value.name || !newProduct.value.price || !newProduct.value.stock) {
    playErrorSound()
    return
  }
  
  products.value.unshift({
    id: newProduct.value.id,
    name: newProduct.value.name,
    price: parseFloat(newProduct.value.price),
    stock: parseInt(newProduct.value.stock),
    category: newProduct.value.category,
    unit: newProduct.value.unit,
    icon: newProduct.value.icon || '⚙️'
  })
  
  // Reset
  newProduct.value = {
    id: '',
    name: '',
    price: null,
    stock: null,
    category: 'Semen & Mortar',
    unit: 'sak',
    icon: '⚙️'
  }
  
  showAddProductModal.value = false
  playChaching()
  triggerNotification("Produk Terdaftar!", "Material baru sukses ditambahkan ke inventaris.")
}

// Print Receipt simulator
const printReceipt = () => {
  playBeep(900, 0.2)
  window.print()
}

// Format Currency
const formatIDR = (num) => {
  return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(num)
}
</script>

<template>
  <div class="app-container">
    <!-- SCAN LASER SIMULATION EFFECT -->
    <div v-if="isScanningEffect" class="scan-laser"></div>

    <!-- SIDEBAR NAVIGATION -->
    <aside class="sidebar">
      <div class="sidebar-top-group">
        <!-- Brand Logo Header -->
        <div class="sidebar-header">
          <div class="logo-container">MB</div>
          <div class="logo-text">
            <h1>MitraBangun</h1>
            <span>POS SYSTEM</span>
          </div>
        </div>

        <!-- Menu Navigation List -->
        <nav class="sidebar-menu">
          <li class="menu-item" :class="{ active: activeTab === 'pos' }">
            <button @click="activeTab = 'pos'; playBeep(800, 0.05)">
              <ShoppingCart :size="18" />
              <span>Kasir POS Terminal</span>
            </button>
          </li>
          <li class="menu-item" :class="{ active: activeTab === 'inventory' }">
            <button @click="activeTab = 'inventory'; playBeep(800, 0.05)">
              <Package :size="18" />
              <span>Inventaris Bahan</span>
            </button>
          </li>
          <li class="menu-item" :class="{ active: activeTab === 'history' }">
            <button @click="activeTab = 'history'; playBeep(800, 0.05)">
              <History :size="18" />
              <span>Log Transaksi</span>
            </button>
          </li>
          <li class="menu-item" :class="{ active: activeTab === 'reports' }">
            <button @click="activeTab = 'reports'; playBeep(800, 0.05)">
              <BarChart3 :size="18" />
              <span>Laporan & Analitik</span>
            </button>
          </li>
        </nav>
      </div>

      <!-- User footer metadata -->
      <div class="sidebar-footer">
        <div class="user-profile">
          <div class="avatar">A</div>
          <div class="user-info">
            <span class="username">Admin Kasir</span>
            <span class="role">Kepala Gudang</span>
          </div>
        </div>
      </div>
    </aside>

    <!-- MAIN APP SHELL -->
    <main class="main-content">
      <!-- TOP NAV INTERACTION BAR -->
      <header class="top-navbar">
        <div class="nav-left">
          <h2 class="nav-title">
            <span v-if="activeTab === 'pos'">Kasir POS Terminal</span>
            <span v-else-if="activeTab === 'inventory'">Manajemen Stok & Harga</span>
            <span v-else-if="activeTab === 'history'">Log Rekapan Penjualan</span>
            <span v-else-if="activeTab === 'reports'">Dashboard Analitik Toko</span>
          </h2>
        </div>

        <div class="nav-right">
          <!-- simulated barcode button -->
          <div class="scanner-simulate">
            <ScanLine :size="16" />
            <span>Barcode Simulator</span>
            <button class="scanner-btn" @click="simulateBarcodeScan">PINDAI RANDOM (F8)</button>
          </div>

          <!-- real-time calendar and clock -->
          <div class="live-clock">
            <span>{{ currentDate }}</span> &bull; <span>{{ currentTime }}</span>
          </div>

          <!-- theme toggler -->
          <button class="theme-toggle" @click="toggleTheme" title="Toggle Light/Dark Theme">
            <Sun v-if="darkTheme" :size="20" />
            <Moon v-else :size="20" />
          </button>
        </div>
      </header>

      <!-- ACTIVE PANEL BODY -->
      <div class="panel-body">
        <!-- 1. POS TERMINAL PANEL -->
        <div v-if="activeTab === 'pos'" class="pos-grid">
          
          <!-- Catalog Section Left side -->
          <div class="catalog-section">
            <div class="catalog-filters">
              <!-- Search bar -->
              <div class="search-wrapper">
                <Search class="search-icon" :size="18" />
                <input 
                  type="text" 
                  placeholder="Cari material bangunan atau input barcode..." 
                  class="search-input"
                  v-model="searchQuery"
                  @keyup.enter="handleBarcodeSubmit"
                />
              </div>

              <!-- Categories pills -->
              <div class="categories-scroll">
                <button 
                  v-for="cat in categories" 
                  :key="cat"
                  class="category-pill"
                  :class="{ active: activeCategory === cat }"
                  @click="selectCategory(cat)"
                >
                  {{ cat }}
                </button>
              </div>
            </div>

            <!-- Product Card Grid -->
            <div class="products-scrollable">
              <div class="products-grid">
                <div v-for="product in filteredProducts" :key="product.id" class="product-card">
                  <div class="product-visual">
                    <span style="font-size: 40px;">{{ product.icon }}</span>
                    <!-- custom tags -->
                    <span class="stock-tag" :class="{ 'low-stock': product.stock <= 10 }">
                      Stok: {{ product.stock }} {{ product.unit }}
                    </span>
                  </div>
                  
                  <div class="product-info">
                    <span class="product-category">{{ product.category }}</span>
                    <h3 class="product-name">{{ product.name }}</h3>
                  </div>

                  <div class="product-footer">
                    <span class="product-price">{{ formatIDR(product.price) }}</span>
                    <button class="add-cart-btn" @click="addToCart(product)" title="Add to Cart">
                      <Plus :size="16" />
                    </button>
                  </div>
                </div>
              </div>

              <!-- Empty product search result state -->
              <div v-if="filteredProducts.length === 0" class="empty-cart-state" style="margin-top: 60px;">
                <AlertTriangle :size="48" style="color: var(--warning);" />
                <p>Material tidak ditemukan. Coba kata kunci atau barcode lainnya.</p>
              </div>
            </div>
          </div>

          <!-- Checkout Cart Section Right side -->
          <div class="cart-drawer">
            <div class="cart-header">
              <div class="cart-title">
                <ShoppingCart :size="20" style="color: var(--primary);" />
                <h3>Keranjang</h3>
                <span class="cart-badge">{{ cart.length }}</span>
              </div>
              <button class="clear-cart-btn" @click="clearCart">Kosongkan</button>
            </div>

            <!-- Cart list scrollable -->
            <div class="cart-items-wrapper">
              <!-- Empty state -->
              <div v-if="cart.length === 0" class="empty-cart-state">
                <ShoppingCart :size="48" style="opacity: 0.15; margin-bottom: 8px;" />
                <p>Belum ada produk terpilih.<br/>Pilih dari katalog di samping atau scan barcode material.</p>
              </div>

              <!-- Cart list -->
              <div v-for="item in cart" :key="item.id" class="cart-item">
                <div class="cart-item-info">
                  <span class="cart-item-name">{{ item.name }}</span>
                  <div class="cart-item-meta">
                    <span>{{ formatIDR(item.price) }} / {{ item.unit }}</span>
                  </div>
                </div>

                <!-- Quantity controls -->
                <div class="qty-controls">
                  <button class="qty-btn" @click="decreaseQty(item.id)">-</button>
                  <input type="text" class="qty-input" :value="item.qty" readonly />
                  <button class="qty-btn" @click="increaseQty(item.id)">+</button>
                </div>

                <!-- Sub total per item -->
                <span class="cart-item-total-price">
                  {{ formatIDR(item.price * item.qty) }}
                </span>

                <!-- Delete -->
                <button class="remove-item-btn" @click="removeFromCart(item.id)">
                  <Trash2 :size="14" />
                </button>
              </div>
            </div>

            <!-- Quick Add Custom Loose Material Input (Common for Toko Bangunan like pasir, semen curah) -->
            <div class="quick-add-custom">
              <span class="quick-add-custom-title">Tambahan Material Curah / Jasa</span>
              <div class="quick-add-form">
                <input type="text" placeholder="Nama item (ex: Pasir 1 Kijang)" v-model="customName" />
                <input type="number" placeholder="Harga (Rp)" v-model="customPrice" />
                <select v-model="customUnit" style="padding: 4px 6px; font-size: 11px;">
                  <option value="rit">Rit</option>
                  <option value="engkel">Engkel</option>
                  <option value="m³">m³</option>
                  <option value="batang">Batang</option>
                  <option value="pcs">Pcs</option>
                  <option value="jasa">Jasa</option>
                </select>
                <button class="quick-add-btn" @click="addCustomItem">Tambah</button>
              </div>
            </div>

            <!-- Total calculations and pay button -->
            <div class="checkout-summary">
              <div class="summary-row">
                <span>Subtotal</span>
                <span>{{ formatIDR(cartSubtotal) }}</span>
              </div>
              <div class="summary-row">
                <span>Diskon (%)</span>
                <input 
                  type="number" 
                  min="0" 
                  max="100" 
                  style="width: 60px; padding: 2px 6px; text-align: right; font-size:12px;" 
                  v-model="discountPercent"
                />
              </div>
              <div class="summary-row">
                <span>Pajak (PPN 11%)</span>
                <span>{{ formatIDR(cartTaxAmount) }}</span>
              </div>

              <!-- Invoice Metadata options -->
              <div class="transaction-meta-inputs">
                <div>
                  <label style="font-size:10px; font-weight:600; color:var(--text-muted);">Nama Pembeli</label>
                  <input type="text" placeholder="Ex: Pak Joko" v-model="customerName" />
                </div>
                <div>
                  <label style="font-size:10px; font-weight:600; color:var(--text-muted);">Pembayaran</label>
                  <select v-model="paymentMethod">
                    <option value="Tunai">Tunai</option>
                    <option value="QRIS">QRIS Instan</option>
                    <option value="Transfer Bank">Transfer Bank</option>
                    <option value="Kredit Tempo">Kredit Tempo</option>
                  </select>
                </div>
              </div>

              <!-- Active Grand total -->
              <div class="summary-row total">
                <span>TOTAL</span>
                <span class="price-highlight">{{ formatIDR(cartTotal) }}</span>
              </div>

              <button class="pay-now-btn" @click="openCheckout">
                <DollarSign :size="18" />
                <span>Bayar Transaksi</span>
              </button>
            </div>
          </div>
        </div>

        <!-- 2. INVENTORY PANEL -->
        <div v-else-if="activeTab === 'inventory'" class="generic-panel-card">
          <div class="panel-header-actions">
            <div class="panel-title-desc">
              <h2>Daftar Material & Inventaris</h2>
              <p>Kelola jumlah persediaan semen, besi, kayu, dan perkakas beserta harga jual toko.</p>
            </div>
            
            <button class="btn-primary-action" @click="showAddProductModal = true; playBeep(900, 0.05)">
              <FilePlus2 :size="16" />
              <span>Tambah Produk Baru</span>
            </button>
          </div>

          <!-- Inventory Table -->
          <div class="table-responsive">
            <table class="premium-table">
              <thead>
                <tr>
                  <th>Kode Barcode</th>
                  <th>Visual</th>
                  <th>Nama Material</th>
                  <th>Kategori</th>
                  <th>Harga Retail</th>
                  <th>Stok Aktif</th>
                  <th>Status Persediaan</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody>
                <tr v-for="product in products" :key="product.id">
                  <td style="font-family: monospace; font-weight: 600;">{{ product.id }}</td>
                  <td style="font-size: 24px; text-align: center;">{{ product.icon }}</td>
                  <td style="font-weight: 600; color: var(--text-heading);">{{ product.name }}</td>
                  <td>{{ product.category }}</td>
                  <td style="font-weight: 700; color: var(--primary);">{{ formatIDR(product.price) }}</td>
                  <td style="font-weight: 600;">{{ product.stock }} {{ product.unit }}</td>
                  <td>
                    <span v-if="product.stock <= 5" class="badge badge-danger">Kritis (Restock)</span>
                    <span v-else-if="product.stock <= 15" class="badge badge-warning">Stok Tipis</span>
                    <span v-else class="badge badge-success">Aman (Melimpah)</span>
                  </td>
                  <td>
                    <div class="action-btn-group">
                      <button class="icon-action-btn" title="Edit Stok" @click="product.stock += 10; playBeep(1000, 0.05)">
                        <Plus :size="14" />
                      </button>
                      <button class="icon-action-btn" title="Hapus Produk" @click="products = products.filter(p => p.id !== product.id); playBeep(450, 0.1)">
                        <Trash2 :size="14" />
                      </button>
                    </div>
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- 3. HISTORY PANEL -->
        <div v-if="activeTab === 'history'" class="pos-grid">
          <!-- Left side list -->
          <div class="generic-panel-card" style="padding: 18px;">
            <div class="panel-header-actions" style="margin-bottom: 12px;">
              <div class="panel-title-desc">
                <h2>Riwayat Penjualan</h2>
                <p>Daftar invoice, pelanggan, dan status lunas pembayaran tempo.</p>
              </div>
            </div>

            <div class="table-responsive">
              <table class="premium-table" style="font-size: 13px;">
                <thead>
                  <tr>
                    <th>Invoice ID</th>
                    <th>Waktu</th>
                    <th>Pelanggan</th>
                    <th>Metode</th>
                    <th>Total Belanja</th>
                    <th>Status</th>
                    <th>Aksi</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="trx in transactions" :key="trx.id">
                    <td style="font-family: monospace; font-weight: 600;">{{ trx.id }}</td>
                    <td>{{ new Date(trx.date).toLocaleTimeString('id-ID') }}</td>
                    <td style="font-weight:600;">{{ trx.customer }}</td>
                    <td>{{ trx.method }}</td>
                    <td style="font-weight: 700; color: var(--primary);">{{ formatIDR(trx.total) }}</td>
                    <td>
                      <span class="badge" :class="trx.status === 'Lunas' ? 'badge-success' : 'badge-warning'">
                        {{ trx.status }}
                      </span>
                    </td>
                    <td>
                      <button class="icon-action-btn" title="Tampilkan Nota Thermal" @click="activeReceipt = trx; playBeep(900, 0.05)">
                        <Printer :size="14" />
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <!-- Right side Live Thermal Receipt Previewer -->
          <div class="cart-drawer" style="padding: 16px; background-color: var(--bg-card);">
            <div class="cart-header" style="padding: 0 0 12px 0;">
              <h3>Struk Printer Kasir</h3>
              <button 
                v-if="activeReceipt" 
                class="btn-primary-action" 
                style="padding: 6px 12px; font-size: 11px;"
                @click="printReceipt"
              >
                <Printer :size="12" /> CETAK STRUK
              </button>
            </div>

            <div v-if="activeReceipt" class="receipt-wrapper" style="margin-top: 12px; overflow-y: auto; flex-grow: 1;">
              <div class="receipt-header">
                <h4>MITRABANGUN HARDWARE</h4>
                <p style="font-size: 10px;">Jl. Jenderal Sudirman No. 44, Jakarta</p>
                <p style="font-size: 10px;">Telp: (021) 555-8910</p>
              </div>

              <div class="receipt-divider"></div>

              <div class="receipt-row">
                <span>Invoice:</span>
                <span>{{ activeReceipt.id }}</span>
              </div>
              <div class="receipt-row">
                <span>Kasir:</span>
                <span>Admin Gudang</span>
              </div>
              <div class="receipt-row">
                <span>Pelanggan:</span>
                <span>{{ activeReceipt.customer }}</span>
              </div>
              <div class="receipt-row">
                <span>Metode:</span>
                <span>{{ activeReceipt.method }}</span>
              </div>
              <div class="receipt-row">
                <span>Tanggal:</span>
                <span>{{ new Date(activeReceipt.date).toLocaleString('id-ID') }}</span>
              </div>

              <div class="receipt-divider"></div>

              <!-- Items list -->
              <div v-for="item in activeReceipt.items" :key="item.id" class="receipt-item-row">
                <div class="receipt-item-details">
                  <span>{{ item.name }}</span>
                </div>
                <div class="receipt-item-details" style="padding-left: 10px; font-size: 11px; opacity: 0.85;">
                  <span>{{ item.qty }} x {{ formatIDR(item.price) }}</span>
                  <span>{{ formatIDR(item.qty * item.price) }}</span>
                </div>
              </div>

              <div class="receipt-divider"></div>

              <div class="receipt-row">
                <span>Subtotal:</span>
                <span>{{ formatIDR(activeReceipt.subtotal) }}</span>
              </div>
              <div v-if="activeReceipt.discount > 0" class="receipt-row">
                <span>Diskon Potongan:</span>
                <span>-{{ formatIDR(activeReceipt.discount) }}</span>
              </div>
              <div class="receipt-row">
                <span>PPN (11%):</span>
                <span>{{ formatIDR(activeReceipt.tax) }}</span>
              </div>

              <div class="receipt-divider"></div>

              <div class="receipt-row" style="font-weight: bold; font-size: 14px;">
                <span>GRAND TOTAL:</span>
                <span>{{ formatIDR(activeReceipt.total) }}</span>
              </div>

              <div class="receipt-divider"></div>
              
              <div class="receipt-footer">
                <p>Terima Kasih Atas Kunjungan Anda!</p>
                <p>Material yang dibeli tidak dapat ditukar</p>
                <p>tanpa membawa struk kasir resmi.</p>
              </div>
            </div>

            <!-- Empty receipts state -->
            <div v-else class="empty-cart-state">
              <FileText :size="48" style="opacity: 0.15;" />
              <p>Pilih salah satu invoice riwayat di sebelah kiri untuk melihat struk printer belanja.</p>
            </div>
          </div>
        </div>

        <!-- 4. REPORTS & ANALYTICS PANEL -->
        <div v-else-if="activeTab === 'reports'" class="analytics-dashboard">
          <!-- TOP STAT CARDS -->
          <div class="stats-grid">
            <div class="stat-card">
              <div class="stat-icon">
                <DollarSign :size="24" />
              </div>
              <div class="stat-info">
                <span class="stat-label">Total Omset Penjualan</span>
                <span class="stat-value">{{ formatIDR(totalRevenueValue) }}</span>
                <span class="stat-trend" style="color: var(--success);">+14.2% dibanding kemarin</span>
              </div>
            </div>

            <div class="stat-card">
              <div class="stat-icon">
                <ShoppingCart :size="24" />
              </div>
              <div class="stat-info">
                <span class="stat-label">Transaksi Berhasil</span>
                <span class="stat-value">{{ totalTransactionsCount }} Struk</span>
                <span class="stat-trend" style="color: var(--success);">+5% Rata-rata Pelayanan</span>
              </div>
            </div>

            <div class="stat-card">
              <div class="stat-icon">
                <Package :size="24" />
              </div>
              <div class="stat-info">
                <span class="stat-label">Volume Material Terjual</span>
                <span class="stat-value">{{ itemsSoldVolume }} Satuan</span>
                <span class="stat-trend" style="color: var(--primary);">Termasuk semen & besi</span>
              </div>
            </div>

            <div class="stat-card">
              <div class="stat-icon" style="background-color: rgba(239, 68, 68, 0.1); color: var(--danger);">
                <AlertTriangle :size="24" />
              </div>
              <div class="stat-info">
                <span class="stat-label">Produk Menipis</span>
                <span class="stat-value" style="color: var(--danger);">{{ lowStockItemsCount }} Item</span>
                <span class="stat-trend" style="color: var(--danger);">Segera restock ke supplier</span>
              </div>
            </div>
          </div>

          <!-- PREMIUM MOCK CHARTS GRID -->
          <div class="charts-grid">
            <!-- Revenue distribution by week -->
            <div class="chart-card">
              <div class="chart-header">
                <h3>Omset Harian Minggu Ini</h3>
                <span style="font-size: 11px; font-weight: 700; color: var(--primary); text-transform: uppercase;">
                  REAL-TIME STATS
                </span>
              </div>
              
              <!-- Pure CSS SVG Bar Graph Chart -->
              <div class="chart-body">
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 60%;">
                    <span class="chart-bar-value">Rp 1.2M</span>
                  </div>
                  <span class="chart-bar-label">Senin</span>
                </div>
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 45%;">
                    <span class="chart-bar-value">Rp 900K</span>
                  </div>
                  <span class="chart-bar-label">Selasa</span>
                </div>
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 80%;">
                    <span class="chart-bar-value">Rp 1.8M</span>
                  </div>
                  <span class="chart-bar-label">Rabu</span>
                </div>
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 35%;">
                    <span class="chart-bar-value">Rp 750K</span>
                  </div>
                  <span class="chart-bar-label">Kamis</span>
                </div>
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 95%;">
                    <span class="chart-bar-value">Rp 2.1M</span>
                  </div>
                  <span class="chart-bar-label">Jumat</span>
                </div>
                <div class="chart-bar-container">
                  <div class="chart-bar-fill" style="height: 70%;">
                    <span class="chart-bar-value">Rp 1.5M</span>
                  </div>
                  <span class="chart-bar-label">Sabtu</span>
                </div>
              </div>
            </div>

            <!-- Material Category Share list -->
            <div class="chart-card">
              <div class="chart-header">
                <h3>Kategori Terlaris</h3>
              </div>

              <div class="category-progress-list">
                <div class="progress-item">
                  <div class="progress-info">
                    <span>Semen & Mortar</span>
                    <span>42%</span>
                  </div>
                  <div class="progress-bar-bg">
                    <div class="progress-bar-fill" style="width: 42%; background-color: var(--primary);"></div>
                  </div>
                </div>

                <div class="progress-item">
                  <div class="progress-info">
                    <span>Besi & Baja</span>
                    <span>28%</span>
                  </div>
                  <div class="progress-bar-bg">
                    <div class="progress-bar-fill" style="width: 28%; background-color: #3b82f6;"></div>
                  </div>
                </div>

                <div class="progress-item">
                  <div class="progress-info">
                    <span>Kayu & Multiplek</span>
                    <span>18%</span>
                  </div>
                  <div class="progress-bar-bg">
                    <div class="progress-bar-fill" style="width: 18%; background-color: #10b981;"></div>
                  </div>
                </div>

                <div class="progress-item">
                  <div class="progress-info">
                    <span>Alat Perkakas</span>
                    <span>12%</span>
                  </div>
                  <div class="progress-bar-bg">
                    <div class="progress-bar-fill" style="width: 12%; background-color: #f59e0b;"></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>

    <!-- CHECKOUT INTERACTIVE MODAL -->
    <div v-if="showCheckoutModal" class="modal-overlay">
      <div class="modal-container">
        <div class="modal-header">
          <h3>Selesaikan Transaksi</h3>
          <button class="modal-close-btn" @click="showCheckoutModal = false">X</button>
        </div>

        <div class="modal-body">
          <div style="text-align: center; margin-bottom: 20px;">
            <span style="font-size: 12px; color: var(--text-muted); text-transform: uppercase; font-weight: 700;">
              Total Tagihan
            </span>
            <h2 style="font-size: 32px; color: var(--primary); margin-top: 4px;">
              {{ formatIDR(cartTotal) }}
            </h2>
          </div>

          <div class="form-group">
            <label>Metode Pembayaran</label>
            <select v-model="paymentMethod" style="width: 100%;">
              <option value="Tunai">Tunai</option>
              <option value="QRIS">QRIS Instan</option>
              <option value="Transfer Bank">Transfer Bank</option>
              <option value="Kredit Tempo">Kredit Tempo</option>
            </select>
          </div>

          <!-- Tunai specifics -->
          <div v-if="paymentMethod === 'Tunai'" class="form-group">
            <label>Uang Tunai Diterima (Rp)</label>
            <input 
              type="number" 
              class="form-control" 
              style="width: 100%; font-size: 18px; font-weight: bold;" 
              v-model="cashReceived"
            />
            
            <!-- Quick Cash presets -->
            <div style="display: flex; gap: 8px; margin-top: 8px;">
              <button 
                class="btn-secondary-action" 
                style="padding: 6px 12px; font-size: 11px;"
                @click="cashReceived = cartTotal"
              >
                Uang Pas
              </button>
              <button 
                class="btn-secondary-action" 
                style="padding: 6px 12px; font-size: 11px;"
                @click="cashReceived = 50000 * Math.ceil(cartTotal / 50000)"
              >
                Pecahan Terdekat
              </button>
            </div>
          </div>

          <!-- QRIS visual satisfaction placeholder -->
          <div v-if="paymentMethod === 'QRIS'" style="display: flex; flex-direction: column; align-items: center; gap: 10px; margin: 12px 0;">
            <QrCode :size="140" style="color: var(--secondary);" />
            <span class="badge badge-success">QRIS DINAMIS AKTIF - PPN SUDAH TERMASUK</span>
          </div>

          <!-- Kredit Tempo details -->
          <div v-if="paymentMethod === 'Kredit Tempo'" class="form-group">
            <label>Jatuh Tempo (Keterangan Invoice)</label>
            <input type="text" value="30 Hari sejak pengiriman barang" readonly style="background-color: var(--bg-app); cursor: not-allowed;" />
            <span class="badge badge-warning" style="margin-top: 6px;">Status Pembayaran: Belum Lunas</span>
          </div>

          <!-- Change calculation -->
          <div v-if="paymentMethod === 'Tunai'" class="summary-row" style="margin-top: 20px; padding: 12px; background-color: var(--bg-app); border-radius: var(--radius-xs);">
            <span style="font-weight: 700;">KEMBALIAN:</span>
            <span style="font-weight: 800; font-size: 16px; color: var(--success);">{{ formatIDR(changeDue) }}</span>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn-secondary-action" @click="showCheckoutModal = false">Batal</button>
          <button class="btn-primary-action" @click="finalizeTransaction">Simpan & Cetak Nota</button>
        </div>
      </div>
    </div>

    <!-- ADD PRODUCT MODAL -->
    <div v-if="showAddProductModal" class="modal-overlay">
      <div class="modal-container">
        <div class="modal-header">
          <h3>Tambah Material Baru</h3>
          <button class="modal-close-btn" @click="showAddProductModal = false">X</button>
        </div>

        <div class="modal-body">
          <div class="form-group">
            <label>Kode Barcode (EAN-13 / Custom)</label>
            <input type="text" placeholder="Masukkan 12 digit barcode" v-model="newProduct.id" />
            <button 
              class="btn-secondary-action" 
              style="padding: 4px 10px; font-size: 10px; margin-top: 4px; align-self: flex-start;"
              @click="newProduct.id = '899' + Math.floor(100000000 + Math.random() * 900000000); playBeep(1200, 0.05)"
            >
              GENERATE RANDOM KODE
            </button>
          </div>

          <div class="form-group">
            <label>Nama Material</label>
            <input type="text" placeholder="Contoh: Kayu Sengon 3x5 (4m)" v-model="newProduct.name" />
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label>Harga Jual Retail (Rp)</label>
              <input type="number" placeholder="Rp" v-model="newProduct.price" />
            </div>
            <div class="form-group">
              <label>Stok Awal</label>
              <input type="number" placeholder="Jumlah" v-model="newProduct.stock" />
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label>Kategori</label>
              <select v-model="newProduct.category">
                <option v-for="cat in categories.slice(1)" :key="cat" :value="cat">{{ cat }}</option>
              </select>
            </div>
            <div class="form-group">
              <label>Satuan Unit</label>
              <select v-model="newProduct.unit">
                <option value="sak">Sak</option>
                <option value="batang">Batang</option>
                <option value="pcs">Pcs</option>
                <option value="dus">Dus</option>
                <option value="pail">Pail</option>
                <option value="rit">Rit</option>
                <option value="m³">m³</option>
              </select>
            </div>
          </div>

          <div class="form-group">
            <label>Pilih Ikon Ilustrasi</label>
            <select v-model="newProduct.icon" style="font-size: 16px;">
              <option value="🧱">🧱 Bata / Semen</option>
              <option value="🪵">🪵 Kayu / Kaso</option>
              <option value="⛓️">⛓️ Besi / Rantai</option>
              <option value="🎨">🎨 Cat / Kimia</option>
              <option value="🚰">🚰 Pipa / Kran</option>
              <option value="🔩">🔩 Paku / Baut</option>
              <option value="🔲">🔲 Keramik / Ubin</option>
              <option value="⚡">⚡ Kabel / Saklar</option>
              <option value="📐">📐 Penggaris / Baja</option>
              <option value="⚙️">⚙️ Lain-lain</option>
            </select>
          </div>
        </div>

        <div class="modal-footer">
          <button class="btn-secondary-action" @click="showAddProductModal = false">Batal</button>
          <button class="btn-primary-action" @click="handleAddProduct">Daftarkan Barang</button>
        </div>
      </div>
    </div>

    <!-- FLOATING NOTIFICATIONS TOAST -->
    <div v-if="notification.show" class="custom-notification">
      <CheckCircle2 :size="20" style="color: var(--success);" />
      <div>
        <div class="custom-notification-title">{{ notification.title }}</div>
        <div class="custom-notification-desc">{{ notification.desc }}</div>
      </div>
    </div>
  </div>
</template>

<style>
/* Any additional local component-level tweaks can reside here, 
   but the global theme styling resides cleanly inside style.css */
</style>
