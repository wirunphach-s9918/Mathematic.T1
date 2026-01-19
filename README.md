<html lang="th" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ความฉลาดรู้ด้านการเงิน - ภารกิจช้อปปิ้ง</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700;800&amp;family=Kanit:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
    }
    
    * {
      font-family: 'Prompt', sans-serif;
    }
    
    .market-bg {
      background: linear-gradient(135deg, #fff7ed 0%, #fef3c7 50%, #fde68a 100%);
    }
    
    .shop-card {
      background: linear-gradient(145deg, #ffffff 0%, #fefce8 100%);
      border: 3px solid #fbbf24;
      transition: all 0.3s ease;
    }
    
    .shop-card:hover {
      transform: translateY(-5px);
      box-shadow: 0 15px 30px rgba(251, 191, 36, 0.3);
    }
    
    .product-item {
      transition: all 0.2s ease;
      cursor: pointer;
    }
    
    .product-item:hover {
      transform: scale(1.02);
    }
    
    .product-item.selected {
      background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%);
      border-color: #22c55e;
    }
    
    .product-item.in-cart {
      opacity: 0.6;
      background: #e5e7eb;
    }
    
    .need-tag {
      background: linear-gradient(135deg, #ef4444 0%, #dc2626 100%);
    }
    
    .want-tag {
      background: linear-gradient(135deg, #8b5cf6 0%, #7c3aed 100%);
    }
    
    .cart-item {
      animation: slideIn 0.3s ease;
    }
    
    @keyframes slideIn {
      from {
        opacity: 0;
        transform: translateX(20px);
      }
      to {
        opacity: 1;
        transform: translateX(0);
      }
    }
    
    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    .bounce {
      animation: bounce 0.5s ease;
    }
    
    @keyframes pulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }
    
    .pulse {
      animation: pulse 2s infinite;
    }
    
    @keyframes confetti {
      0% { transform: translateY(0) rotate(0deg); opacity: 1; }
      100% { transform: translateY(100px) rotate(720deg); opacity: 0; }
    }
    
    .confetti {
      animation: confetti 1s ease forwards;
    }
    
    .tab-btn {
      transition: all 0.3s ease;
    }
    
    .tab-btn.active {
      background: linear-gradient(135deg, #f97316 0%, #ea580c 100%);
      color: white;
      transform: scale(1.05);
    }
    
    .money-display {
      background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);
      text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
    }
    
    .warning {
      background: linear-gradient(135deg, #fef08a 0%, #fde047 100%);
      border: 2px solid #eab308;
    }
    
    .danger {
      background: linear-gradient(135deg, #fecaca 0%, #fca5a5 100%);
      border: 2px solid #ef4444;
    }
    
    .shop-banner {
      background: linear-gradient(135deg, #fb923c 0%, #f97316 50%, #ea580c 100%);
    }
    
    .compare-highlight {
      background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%);
      border: 2px dashed #3b82f6;
    }
    
    .best-deal {
      background: linear-gradient(135deg, #dcfce7 0%, #bbf7d0 100%);
      border: 2px solid #22c55e;
    }
    
    .scrollbar-hide::-webkit-scrollbar {
      display: none;
    }
    
    .scrollbar-hide {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    
    .step-indicator {
      transition: all 0.3s ease;
    }
    
    .step-indicator.active {
      background: #f97316;
      color: white;
      transform: scale(1.2);
    }
    
    .step-indicator.completed {
      background: #22c55e;
      color: white;
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full market-bg overflow-auto">
  <div id="app" class="min-h-full w-full"><!-- Header -->
   <header class="shop-banner text-white py-4 px-4 shadow-lg sticky top-0 z-50">
    <div class="max-w-6xl mx-auto">
     <div class="flex items-center justify-between flex-wrap gap-2">
      <div class="flex items-center gap-3"><span class="text-4xl">🛒</span>
       <div>
        <h1 id="main-title" class="text-xl md:text-2xl font-bold">ความฉลาดรู้ด้านการเงิน</h1>
        <p class="text-orange-100 text-sm">ภารกิจช้อปปิ้ง: เลือกให้ดี มีเงินเหลือ</p>
        <p id="teacher-name" class="text-orange-100 text-xs mt-1">ครูผู้สอน: นางวิรัลพัชษ์ สว่างเดือน</p>
       </div>
      </div>
      <div class="money-display px-4 py-2 rounded-xl text-white font-bold text-lg md:text-xl shadow-lg"><span id="budget-text">💰 งบประมาณ: </span> <span id="remaining-budget">500</span> บาท
      </div>
     </div><!-- Progress Steps -->
     <div class="flex items-center justify-center gap-2 mt-4 flex-wrap">
      <div class="step-indicator active w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold bg-white/30" data-step="1">
       1
      </div>
      <div class="w-8 h-1 bg-white/30 rounded hidden sm:block"></div>
      <div class="step-indicator w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold bg-white/30" data-step="2">
       2
      </div>
      <div class="w-8 h-1 bg-white/30 rounded hidden sm:block"></div>
      <div class="step-indicator w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold bg-white/30" data-step="3">
       3
      </div>
      <div class="w-8 h-1 bg-white/30 rounded hidden sm:block"></div>
      <div class="step-indicator w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold bg-white/30" data-step="4">
       4
      </div>
     </div>
     <div class="text-center text-orange-100 text-xs mt-1"><span id="step-label">ขั้นที่ 1: สำรวจตลาด</span>
     </div>
    </div>
   </header><!-- Main Content -->
   <main class="max-w-6xl mx-auto p-4"><!-- Introduction Section -->
    <section id="intro-section" class="bg-white rounded-2xl shadow-lg p-6 mb-6">
     <div class="flex items-start gap-4"><span class="text-5xl">👨‍🏫</span>
      <div>
       <h2 class="text-xl font-bold text-orange-600 mb-2">สถานการณ์วันนี้</h2>
       <p class="text-gray-700 leading-relaxed">"วันนี้เราจะไปเที่ยว shopping สุดสัปดาห์! คุณพ่อคุณแม่ให้เงิน <strong class="text-green-600">500 บาท</strong> เพื่อไปซื้อของใช้ส่วนตัวที่จำเป็นเล็กน้อยและหาของที่น่าสนใจติดไม้ติดมือกลับมา"</p>
       <div class="mt-4 p-4 bg-amber-50 rounded-xl border-2 border-amber-200">
        <p class="text-amber-800 font-medium flex items-center gap-2"><span class="text-2xl">💡</span> "ในตลาดนัดมีของเยอะแยะเลย แต่เรามีเงินจำกัดนะ และบางทีของชิ้นเดียวกันก็อาจจะมีหลายร้านขายด้วยราคาที่ต่างกันด้วย เราต้องเลือกให้ดี ๆ และยังมีร้านให้ส่วนลดด้วยนะ!"</p>
       </div>
      </div>
     </div><!-- Need vs Want Explanation -->
     <div class="grid md:grid-cols-2 gap-4 mt-6">
      <div class="bg-red-50 rounded-xl p-4 border-2 border-red-200">
       <div class="flex items-center gap-2 mb-2"><span class="need-tag text-white px-3 py-1 rounded-full text-sm font-bold">NEED</span> <span class="text-xl">📌</span>
       </div>
       <h3 class="font-bold text-red-700 mb-1">สิ่งจำเป็น (Needs)</h3>
       <p class="text-red-600 text-sm">สิ่งที่ต้องใช้จริง ๆ ในชีวิตประจำวัน เช่น อุปกรณ์การเรียน ของใช้ที่หมด</p>
      </div>
      <div class="bg-purple-50 rounded-xl p-4 border-2 border-purple-200">
       <div class="flex items-center gap-2 mb-2"><span class="want-tag text-white px-3 py-1 rounded-full text-sm font-bold">WANT</span> <span class="text-xl">💭</span>
       </div>
       <h3 class="font-bold text-purple-700 mb-1">สิ่งที่อยากได้ (Wants)</h3>
       <p class="text-purple-600 text-sm">สิ่งที่ไม่จำเป็น แต่อยากมี เช่น ขนม ของเล่น ของตกแต่ง</p>
      </div>
     </div>
    </section><!-- Shop Tabs -->
    <div class="flex flex-wrap gap-2 mb-4 justify-center"><button class="tab-btn active px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="all"> 🏪 ทุกร้าน </button> <button class="tab-btn px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="stationery"> ✏️ ร้านเครื่องเขียน </button> <button class="tab-btn px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="clothes"> 👕 ร้านเสื้อผ้า </button> <button class="tab-btn px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="snacks"> 🍿 ร้านขนม </button> <button class="tab-btn px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="toys"> 🎮 ร้านของเล่น </button> <button class="tab-btn px-4 py-2 rounded-full font-medium bg-white shadow" data-shop="accessories"> 🎀 ร้านเครื่องประดับ </button>
    </div>
    <div class="grid lg:grid-cols-3 gap-6"><!-- Market Section -->
     <div class="lg:col-span-2">
      <div id="market-area" class="grid sm:grid-cols-2 gap-4"><!-- Products will be rendered here -->
      </div>
     </div><!-- Cart Section -->
     <div class="lg:col-span-1">
      <div class="bg-white rounded-2xl shadow-lg p-4 sticky top-32">
       <h2 class="text-lg font-bold text-orange-600 mb-3 flex items-center gap-2">🛍️ ตะกร้าสินค้าของฉัน <span id="cart-count" class="bg-orange-500 text-white text-sm px-2 py-0.5 rounded-full">0</span></h2><!-- Budget Status -->
       <div id="budget-status" class="mb-4 p-3 rounded-xl bg-green-50 border-2 border-green-200">
        <div class="flex justify-between items-center mb-2"><span class="text-gray-600">งบประมาณทั้งหมด:</span> <span class="font-bold">500 บาท</span>
        </div>
        <div id="subtotal-display" class="flex justify-between items-center mb-1 hidden"><span class="text-gray-600 text-sm">ราคาสินค้า:</span> <span id="subtotal-amount" class="font-medium">0 บาท</span>
        </div>
        <div id="discount-display" class="flex justify-between items-center mb-2 hidden"><span class="text-green-600 text-sm">💰 ส่วนลด:</span> <span id="discount-amount" class="font-bold text-green-600">-0 บาท</span>
        </div>
        <div class="flex justify-between items-center mb-2"><span class="text-gray-600">ใช้ไป:</span> <span id="spent-amount" class="font-bold text-orange-600">0 บาท</span>
        </div>
        <div class="h-3 bg-gray-200 rounded-full overflow-hidden">
         <div id="budget-bar" class="h-full bg-green-500 rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
        <div class="flex justify-between items-center mt-2"><span class="font-bold text-green-600">คงเหลือ:</span> <span id="remaining-display" class="font-bold text-green-600 text-lg">500 บาท</span>
        </div>
       </div><!-- Cart Items -->
       <div id="cart-items" class="space-y-2 max-h-64 overflow-y-auto scrollbar-hide mb-4">
        <p class="text-gray-400 text-center py-8">ยังไม่มีสินค้าในตะกร้า</p>
       </div><!-- Cart Summary by Type -->
       <div id="cart-summary" class="hidden mb-4">
        <div class="grid grid-cols-2 gap-2 text-sm mb-2">
         <div class="bg-red-50 p-2 rounded-lg"><span class="text-red-600 font-medium">📌 สิ่งจำเป็น:</span>
          <div><span id="needs-total" class="font-bold">0 บาท</span> <span id="needs-percent" class="text-xs text-red-500 block">(0%)</span>
          </div>
         </div>
         <div class="bg-purple-50 p-2 rounded-lg"><span class="text-purple-600 font-medium">💭 อยากได้:</span>
          <div><span id="wants-total" class="font-bold">0 บาท</span> <span id="wants-percent" class="text-xs text-purple-500 block">(0%)</span>
          </div>
         </div>
        </div>
        <div class="bg-green-50 p-2 rounded-lg"><span class="text-green-600 font-medium">💰 เงินออม:</span>
         <div><span id="savings-amount" class="font-bold">500 บาท</span> <span id="savings-percent" class="text-xs text-green-500 block">(100%)</span>
         </div>
        </div>
       </div><!-- Discount Details -->
       <div id="discount-details" class="hidden mb-4 p-3 bg-green-50 rounded-xl border-2 border-green-200">
        <h3 class="text-sm font-bold text-green-700 mb-2">🎁 ส่วนลดที่ได้รับ</h3>
        <div id="discount-list" class="space-y-1 text-xs"><!-- Discount items will be rendered here -->
        </div>
       </div><!-- Action Buttons -->
       <div class="space-y-2"><button id="checkout-btn" class="w-full py-3 bg-gradient-to-r from-green-500 to-emerald-600 text-white font-bold rounded-xl shadow-lg hover:shadow-xl transition-all disabled:opacity-50 disabled:cursor-not-allowed" disabled> ✅ ยืนยันการซื้อ </button> <button id="clear-cart-btn" class="w-full py-2 bg-gray-100 text-gray-600 font-medium rounded-xl hover:bg-gray-200 transition-all"> 🗑️ ล้างตะกร้า </button>
       </div>
      </div>
     </div>
    </div><!-- Compare Section -->
    <section id="compare-section" class="mt-6 hidden">
     <div class="bg-blue-50 rounded-2xl shadow-lg p-6 border-2 border-blue-200">
      <h2 class="text-xl font-bold text-blue-600 mb-4 flex items-center gap-2">🔍 นักสืบราคา - เปรียบเทียบสินค้า</h2>
      <div id="compare-items" class="grid md:grid-cols-3 gap-4"><!-- Compare items will be rendered here -->
      </div>
     </div>
    </section><!-- Summary Section (Hidden initially) -->
    <section id="summary-section" class="mt-6 hidden">
     <div class="bg-white rounded-2xl shadow-lg p-6">
      <div class="text-center mb-6"><span class="text-6xl block mb-4">🎉</span>
       <h2 class="text-2xl font-bold text-orange-600">สรุปการช้อปปิ้งของฉัน</h2>
      </div>
      <div class="grid md:grid-cols-2 gap-6"><!-- Purchase Summary -->
       <div class="bg-gradient-to-br from-orange-50 to-amber-50 rounded-xl p-4 border-2 border-orange-200">
        <h3 class="font-bold text-orange-700 mb-3">📋 รายการที่ซื้อ</h3>
        <div id="purchased-list" class="space-y-2 max-h-48 overflow-y-auto"><!-- Purchased items -->
        </div>
        <div class="mt-4 pt-4 border-t-2 border-orange-200">
         <div id="summary-discount-section" class="hidden mb-2">
          <div class="flex justify-between text-sm"><span>ราคาสินค้า:</span> <span id="summary-subtotal">0 บาท</span>
          </div>
          <div class="flex justify-between text-sm text-green-600"><span>ส่วนลด:</span> <span id="summary-discount">-0 บาท</span>
          </div>
         </div>
         <div class="flex justify-between text-lg font-bold"><span>รวมทั้งหมด:</span> <span id="final-total" class="text-orange-600">0 บาท</span>
         </div>
         <div class="flex justify-between text-lg font-bold text-green-600 mt-2"><span>เงินคงเหลือ:</span> <span id="final-remaining">500 บาท</span>
         </div>
        </div>
       </div><!-- Reflection -->
       <div class="bg-gradient-to-br from-green-50 to-emerald-50 rounded-xl p-4 border-2 border-green-200">
        <h3 class="font-bold text-green-700 mb-3">✍️ สะท้อนการเรียนรู้</h3>
        <div class="space-y-3">
         <div><label class="text-sm text-gray-600 block mb-1">เหตุผลที่ฉันเลือกซื้อสินค้าเหล่านี้:</label> <textarea id="reason-input" class="w-full p-2 border-2 border-green-200 rounded-lg text-sm" rows="3" placeholder="เขียนเหตุผลของคุณ..."></textarea>
         </div>
         <div><label class="text-sm text-gray-600 block mb-1">สิ่งที่ฉันได้เรียนรู้จากการช้อปปิ้งครั้งนี้:</label> <textarea id="learning-input" class="w-full p-2 border-2 border-green-200 rounded-lg text-sm" rows="3" placeholder="เขียนสิ่งที่เรียนรู้..."></textarea>
         </div>
        </div>
       </div>
      </div><!-- Key Learnings -->
      <div class="mt-6 bg-gradient-to-r from-amber-100 to-orange-100 rounded-xl p-4">
       <h3 class="font-bold text-orange-700 mb-3 text-center">💡 บทเรียนสำคัญ</h3>
       <div class="grid sm:grid-cols-2 md:grid-cols-4 gap-3">
        <div class="bg-white rounded-lg p-3 text-center"><span class="text-2xl block mb-1">💰</span>
         <p class="text-xs text-gray-600">งบประมาณคือกรอบ ช่วยไม่ให้ใช้จ่ายเกินตัว</p>
        </div>
        <div class="bg-white rounded-lg p-3 text-center"><span class="text-2xl block mb-1">⚖️</span>
         <p class="text-xs text-gray-600">แยกแยะความจำเป็น vs ความอยากได้</p>
        </div>
        <div class="bg-white rounded-lg p-3 text-center"><span class="text-2xl block mb-1">🔍</span>
         <p class="text-xs text-gray-600">เปรียบเทียบราคา ได้ของดีประหยัดเงิน</p>
        </div>
        <div class="bg-white rounded-lg p-3 text-center"><span class="text-2xl block mb-1">🎁</span>
         <p class="text-xs text-gray-600">ใช้ส่วนลดอย่างฉลาด ประหยัดมากขึ้น</p>
        </div>
       </div>
      </div><!-- Badges -->
      <div id="badges-section" class="mt-6 text-center">
       <h3 class="font-bold text-gray-700 mb-3">🏆 เหรียญรางวัลของคุณ</h3>
       <div id="badges" class="flex flex-wrap justify-center gap-3"><!-- Badges will be rendered here -->
       </div>
      </div>
      <div class="text-center mt-6"><button id="restart-btn" class="px-6 py-3 bg-gradient-to-r from-orange-500 to-amber-500 text-white font-bold rounded-xl shadow-lg hover:shadow-xl transition-all"> 🔄 เริ่มช้อปปิ้งใหม่ </button>
      </div>
     </div>
    </section>
   </main><!-- Footer -->
   <footer class="text-center py-4 text-orange-700 text-sm">
    <p>🎓 ห้องเรียนการเงินครูตาว - คณิตศาสตร์เพื่อความฉลาดรู้ทางการเงิน (Financial Literacy) + Coding Mini Web App</p>
   </footer>
  </div>
  <script>
    // Default Configuration
    const defaultConfig = {
      app_title: 'ความฉลาดรู้ด้านการเงิน',
      teacher_name: 'นางวิรัลพัชษ์ สว่างเดือน',
      budget_label: 'งบประมาณ',
      primary_color: '#f97316',
      secondary_color: '#fef3c7',
      text_color: '#1f2937',
      accent_color: '#22c55e',
      bg_color: '#fff7ed'
    };

    let config = { ...defaultConfig };

    // Shop Discounts Configuration
    const shopDiscounts = {
      'ร้านเครื่องเขียนป้าแมว': { type: 'threshold', minAmount: 50, discount: 5, label: 'ซื้อครบ 50฿ ลด 5฿' },
      'ร้านเครื่องเขียนลุงสม': { type: 'percent', percent: 2, label: 'ลดทั้งร้าน 2%' },
      'ร้านเสื้อผ้าน้องหนู': { type: 'percent', percent: 5, label: 'ลดทั้งร้าน 5%' },
      'ร้านเสื้อผ้าคุณป้า': { type: 'threshold', minAmount: 100, discount: 10, label: 'ซื้อครบ 100฿ ลด 10฿' },
      'ร้านขนมคุณยาย': { type: 'percent', percent: 3, label: 'ลดทั้งร้าน 3%' },
      'ร้านขนมน้าเล็ก': { type: 'threshold', minAmount: 50, discount: 5, label: 'ซื้อครบ 50฿ ลด 5฿' },
      'ร้านของเล่นพี่ต้น': { type: 'second_item', percent: 10, label: 'ซื้อชิ้นที่ 2 ลด 10%' },
      'ร้านของเล่นน้องนุ่น': { type: 'threshold', minAmount: 50, discount: 5, label: 'ซื้อครบ 50฿ ลด 5฿' },
      'ร้านเครื่องประดับพี่ฝน': { type: 'percent', percent: 10, label: 'ลดทั้งร้าน 10%' },
      'ร้านเครื่องประดับน้องแพร': { type: 'percent', percent: 5, label: 'ลดทั้งร้าน 5%' }
    };

    // Product Data
    const products = [
      // Stationery Shop 1
      { id: 1, name: 'ปากกาลูกลื่น', price: 15, shop: 'stationery', shopName: 'ร้านเครื่องเขียนป้าแมว', type: 'need', emoji: '🖊️', compareGroup: 'pen' },
      { id: 2, name: 'ดินสอ 2B', price: 8, shop: 'stationery', shopName: 'ร้านเครื่องเขียนป้าแมว', type: 'need', emoji: '✏️', compareGroup: 'pencil' },
      { id: 3, name: 'ยางลบ', price: 10, shop: 'stationery', shopName: 'ร้านเครื่องเขียนป้าแมว', type: 'need', emoji: '🧹', compareGroup: 'eraser' },
      { id: 4, name: 'ไม้บรรทัด', price: 20, shop: 'stationery', shopName: 'ร้านเครื่องเขียนป้าแมว', type: 'need', emoji: '📏', compareGroup: 'ruler' },
      { id: 5, name: 'สมุดโน้ต', price: 35, shop: 'stationery', shopName: 'ร้านเครื่องเขียนป้าแมว', type: 'need', emoji: '📓', compareGroup: 'notebook' },
      
      // Stationery Shop 2 (Different prices for comparison)
      { id: 6, name: 'ปากกาลูกลื่น', price: 12, shop: 'stationery', shopName: 'ร้านเครื่องเขียนลุงสม', type: 'need', emoji: '🖊️', compareGroup: 'pen' },
      { id: 7, name: 'ดินสอ 2B', price: 10, shop: 'stationery', shopName: 'ร้านเครื่องเขียนลุงสม', type: 'need', emoji: '✏️', compareGroup: 'pencil' },
      { id: 8, name: 'ยางลบ', price: 8, shop: 'stationery', shopName: 'ร้านเครื่องเขียนลุงสม', type: 'need', emoji: '🧹', compareGroup: 'eraser' },
      { id: 9, name: 'สมุดโน้ต', price: 30, shop: 'stationery', shopName: 'ร้านเครื่องเขียนลุงสม', type: 'need', emoji: '📓', compareGroup: 'notebook' },
      
      // Clothes Shop
      { id: 10, name: 'ถุงเท้านักเรียน', price: 35, shop: 'clothes', shopName: 'ร้านเสื้อผ้าน้องหนู', type: 'need', emoji: '🧦', compareGroup: 'socks' },
      { id: 11, name: 'ถุงเท้านักเรียน', price: 40, shop: 'clothes', shopName: 'ร้านเสื้อผ้าคุณป้า', type: 'need', emoji: '🧦', compareGroup: 'socks' },
      { id: 12, name: 'เสื้อยืด', price: 120, shop: 'clothes', shopName: 'ร้านเสื้อผ้าน้องหนู', type: 'want', emoji: '👕', compareGroup: 'shirt' },
      { id: 13, name: 'เสื้อยืด', price: 99, shop: 'clothes', shopName: 'ร้านเสื้อผ้าคุณป้า', type: 'want', emoji: '👕', compareGroup: 'shirt' },
      { id: 14, name: 'หมวกแก๊ป', price: 80, shop: 'clothes', shopName: 'ร้านเสื้อผ้าน้องหนู', type: 'want', emoji: '🧢' },
      { id: 15, name: 'กิ๊บติดผม', price: 25, shop: 'clothes', shopName: 'ร้านเสื้อผ้าคุณป้า', type: 'want', emoji: '💇' },
      
      // Snacks Shop
      { id: 16, name: 'ขนมปังกรอบ', price: 20, shop: 'snacks', shopName: 'ร้านขนมคุณยาย', type: 'want', emoji: '🍞' },
      { id: 17, name: 'น้ำผลไม้กล่อง', price: 15, shop: 'snacks', shopName: 'ร้านขนมคุณยาย', type: 'want', emoji: '🧃' },
      { id: 18, name: 'ไอศกรีม', price: 25, shop: 'snacks', shopName: 'ร้านขนมคุณยาย', type: 'want', emoji: '🍦' },
      { id: 19, name: 'ลูกอม', price: 10, shop: 'snacks', shopName: 'ร้านขนมน้าเล็ก', type: 'want', emoji: '🍬' },
      { id: 20, name: 'ช็อกโกแลต', price: 45, shop: 'snacks', shopName: 'ร้านขนมน้าเล็ก', type: 'want', emoji: '🍫' },
      { id: 21, name: 'คุกกี้', price: 35, shop: 'snacks', shopName: 'ร้านขนมน้าเล็ก', type: 'want', emoji: '🍪' },
      
      // Toys Shop
      { id: 22, name: 'รถของเล่น', price: 150, shop: 'toys', shopName: 'ร้านของเล่นพี่ต้น', type: 'want', emoji: '🚗' },
      { id: 23, name: 'ตุ๊กตาหมี', price: 180, shop: 'toys', shopName: 'ร้านของเล่นพี่ต้น', type: 'want', emoji: '🧸' },
      { id: 24, name: 'ลูกบอล', price: 60, shop: 'toys', shopName: 'ร้านของเล่นพี่ต้น', type: 'want', emoji: '⚽' },
      { id: 25, name: 'การ์ดเกม', price: 40, shop: 'toys', shopName: 'ร้านของเล่นน้องนุ่น', type: 'want', emoji: '🃏' },
      { id: 26, name: 'สติกเกอร์', price: 15, shop: 'toys', shopName: 'ร้านของเล่นน้องนุ่น', type: 'want', emoji: '⭐' },
      { id: 27, name: 'ดินน้ำมัน', price: 25, shop: 'toys', shopName: 'ร้านของเล่นน้องนุ่น', type: 'need', emoji: '🎨' },
      
      // Accessories Shop
      { id: 28, name: 'พวงกุญแจ', price: 30, shop: 'accessories', shopName: 'ร้านเครื่องประดับพี่ฝน', type: 'want', emoji: '🔑' },
      { id: 29, name: 'สายคล้องคอ', price: 45, shop: 'accessories', shopName: 'ร้านเครื่องประดับพี่ฝน', type: 'want', emoji: '🎀' },
      { id: 30, name: 'กระเป๋าใส่ดินสอ', price: 55, shop: 'accessories', shopName: 'ร้านเครื่องประดับพี่ฝน', type: 'need', emoji: '👝' },
      { id: 31, name: 'กระเป๋าใส่ดินสอ', price: 65, shop: 'accessories', shopName: 'ร้านเครื่องประดับน้องแพร', type: 'need', emoji: '👝', compareGroup: 'pencilcase' },
      { id: 32, name: 'สร้อยข้อมือ', price: 35, shop: 'accessories', shopName: 'ร้านเครื่องประดับน้องแพร', type: 'want', emoji: '📿' }
    ];

    // State
    let cart = [];
    let currentShop = 'all';
    let budget = 500;
    let currentStep = 1;

    // DOM Elements
    const marketArea = document.getElementById('market-area');
    const cartItems = document.getElementById('cart-items');
    const cartCount = document.getElementById('cart-count');
    const remainingBudget = document.getElementById('remaining-budget');
    const spentAmount = document.getElementById('spent-amount');
    const remainingDisplay = document.getElementById('remaining-display');
    const budgetBar = document.getElementById('budget-bar');
    const budgetStatus = document.getElementById('budget-status');
    const cartSummary = document.getElementById('cart-summary');
    const needsTotal = document.getElementById('needs-total');
    const wantsTotal = document.getElementById('wants-total');
    const checkoutBtn = document.getElementById('checkout-btn');
    const clearCartBtn = document.getElementById('clear-cart-btn');
    const compareSection = document.getElementById('compare-section');
    const summarySection = document.getElementById('summary-section');

    // Calculate discounts for shops
    function calculateShopDiscounts() {
      const discounts = {};
      
      // Group cart items by shop
      const shopGroups = {};
      cart.forEach(item => {
        if (!shopGroups[item.shopName]) {
          shopGroups[item.shopName] = [];
        }
        shopGroups[item.shopName].push(item);
      });
      
      // Calculate discount for each shop
      Object.entries(shopGroups).forEach(([shopName, items]) => {
        const shopDiscount = shopDiscounts[shopName];
        if (!shopDiscount) {
          discounts[shopName] = { amount: 0, label: '' };
          return;
        }
        
        const subtotal = items.reduce((sum, item) => sum + item.price, 0);
        
        if (shopDiscount.type === 'threshold') {
          // Discount when reaching minimum amount
          if (subtotal >= shopDiscount.minAmount) {
            discounts[shopName] = { amount: shopDiscount.discount, label: shopDiscount.label };
          } else {
            discounts[shopName] = { amount: 0, label: `ซื้อเพิ่มอีก ${shopDiscount.minAmount - subtotal}฿ เพื่อรับส่วนลด` };
          }
        } else if (shopDiscount.type === 'percent') {
          // Percentage discount on all items from shop
          const discountAmount = Math.round(subtotal * shopDiscount.percent / 100);
          discounts[shopName] = { amount: discountAmount, label: shopDiscount.label };
        } else if (shopDiscount.type === 'second_item') {
          // Discount on second item (must be cheaper)
          if (items.length >= 2) {
            const sortedItems = [...items].sort((a, b) => a.price - b.price);
            const secondItemDiscount = Math.round(sortedItems[0].price * shopDiscount.percent / 100);
            discounts[shopName] = { amount: secondItemDiscount, label: `${shopDiscount.label} (${sortedItems[0].name})` };
          } else {
            discounts[shopName] = { amount: 0, label: 'ซื้อเพิ่ม 1 ชิ้นเพื่อรับส่วนลด' };
          }
        }
      });
      
      return discounts;
    }

    function getTotalDiscount() {
      const shopDiscountsMap = calculateShopDiscounts();
      return Object.values(shopDiscountsMap).reduce((sum, discount) => sum + discount.amount, 0);
    }

    // Render Products
    function renderProducts() {
      const filteredProducts = currentShop === 'all' 
        ? products 
        : products.filter(p => p.shop === currentShop);
      
      // Group by shop
      const shopGroups = {};
      filteredProducts.forEach(p => {
        if (!shopGroups[p.shopName]) {
          shopGroups[p.shopName] = [];
        }
        shopGroups[p.shopName].push(p);
      });

      marketArea.innerHTML = '';
      
      Object.entries(shopGroups).forEach(([shopName, items]) => {
        const shopCard = document.createElement('div');
        shopCard.className = 'shop-card rounded-2xl p-4';
        
        const shopIcon = getShopIcon(items[0].shop);
        const discount = shopDiscounts[shopName];
        
        shopCard.innerHTML = `
          <div class="flex items-center gap-2 mb-3 pb-2 border-b-2 border-amber-200">
            <span class="text-2xl">${shopIcon}</span>
            <div class="flex-1">
              <h3 class="font-bold text-amber-800">${shopName}</h3>
              ${discount ? `<p class="text-xs bg-red-500 text-white px-2 py-0.5 rounded-full inline-block mt-1">🎁 ${discount.label}</p>` : ''}
            </div>
          </div>
          <div class="space-y-2">
            ${items.map(item => {
              const inCart = cart.some(c => c.id === item.id);
              const isBestDeal = isCheapest(item);
              return `
                <div class="product-item ${inCart ? 'in-cart' : ''} ${isBestDeal ? 'best-deal' : ''} bg-white rounded-xl p-3 border-2 border-gray-100 flex items-center justify-between" data-id="${item.id}">
                  <div class="flex items-center gap-2">
                    <span class="text-2xl">${item.emoji}</span>
                    <div>
                      <p class="font-medium text-gray-800">${item.name}</p>
                      <div class="flex items-center gap-2">
                        <span class="${item.type === 'need' ? 'need-tag' : 'want-tag'} text-white text-xs px-2 py-0.5 rounded-full">
                          ${item.type === 'need' ? 'NEED' : 'WANT'}
                        </span>
                        ${isBestDeal ? '<span class="text-xs text-green-600 font-medium">✨ ราคาดีที่สุด!</span>' : ''}
                      </div>
                    </div>
                  </div>
                  <div class="text-right">
                    <p class="font-bold text-orange-600">${item.price} บาท</p>
                    <button class="add-to-cart-btn mt-1 px-3 py-1 ${inCart ? 'bg-gray-300 text-gray-500' : 'bg-orange-500 text-white hover:bg-orange-600'} rounded-lg text-sm font-medium transition-all" ${inCart ? 'disabled' : ''}>
                      ${inCart ? '✓ ในตะกร้า' : '+ เพิ่ม'}
                    </button>
                  </div>
                </div>
              `;
            }).join('')}
          </div>
        `;
        
        marketArea.appendChild(shopCard);
      });

      // Add event listeners
      document.querySelectorAll('.add-to-cart-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const productItem = e.target.closest('.product-item');
          const productId = parseInt(productItem.dataset.id);
          addToCart(productId);
        });
      });

      // Update compare section
      updateCompareSection();
    }

    function getShopIcon(shopType) {
      const icons = {
        stationery: '✏️',
        clothes: '👕',
        snacks: '🍿',
        toys: '🎮',
        accessories: '🎀'
      };
      return icons[shopType] || '🏪';
    }

    function isCheapest(product) {
      if (!product.compareGroup) return false;
      const sameProducts = products.filter(p => p.compareGroup === product.compareGroup);
      if (sameProducts.length <= 1) return false;
      const minPrice = Math.min(...sameProducts.map(p => p.price));
      return product.price === minPrice;
    }

    function addToCart(productId) {
      const product = products.find(p => p.id === productId);
      if (!product || cart.some(c => c.id === productId)) return;

      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);
      const currentDiscount = getTotalDiscount();
      const spent = subtotal - currentDiscount;
      
      if (spent + product.price > budget) {
        showBudgetWarning();
        return;
      }

      cart.push(product);
      updateCart();
      renderProducts();
      updateStep(2);
    }

    function removeFromCart(productId) {
      cart = cart.filter(c => c.id !== productId);
      updateCart();
      renderProducts();
    }

    function updateCart() {
      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);
      const totalDiscount = getTotalDiscount();
      const spent = subtotal - totalDiscount;
      const remaining = budget - spent;
      const percentage = (spent / budget) * 100;

      // Update displays
      cartCount.textContent = cart.length;
      remainingBudget.textContent = remaining;
      spentAmount.textContent = spent + ' บาท';
      remainingDisplay.textContent = remaining + ' บาท';
      budgetBar.style.width = percentage + '%';

      // Update budget status styling
      if (percentage > 90) {
        budgetBar.className = 'h-full bg-red-500 rounded-full transition-all duration-300';
        budgetStatus.className = 'mb-4 p-3 rounded-xl danger';
      } else if (percentage > 70) {
        budgetBar.className = 'h-full bg-yellow-500 rounded-full transition-all duration-300';
        budgetStatus.className = 'mb-4 p-3 rounded-xl warning';
      } else {
        budgetBar.className = 'h-full bg-green-500 rounded-full transition-all duration-300';
        budgetStatus.className = 'mb-4 p-3 rounded-xl bg-green-50 border-2 border-green-200';
      }

      // Show/hide discount info
      const subtotalDisplay = document.getElementById('subtotal-display');
      const discountDisplay = document.getElementById('discount-display');
      const subtotalAmount = document.getElementById('subtotal-amount');
      const discountAmount = document.getElementById('discount-amount');
      
      if (totalDiscount > 0) {
        subtotalDisplay.classList.remove('hidden');
        discountDisplay.classList.remove('hidden');
        subtotalAmount.textContent = subtotal + ' บาท';
        discountAmount.textContent = '-' + totalDiscount + ' บาท';
      } else {
        subtotalDisplay.classList.add('hidden');
        discountDisplay.classList.add('hidden');
      }

      // Update discount details
      const discountDetails = document.getElementById('discount-details');
      const discountList = document.getElementById('discount-list');
      const shopDiscountsMap = calculateShopDiscounts();
      const hasDiscounts = Object.values(shopDiscountsMap).some(d => d.amount > 0);
      
      if (hasDiscounts || cart.length > 0) {
        discountDetails.classList.remove('hidden');
        discountList.innerHTML = Object.entries(shopDiscountsMap)
          .filter(([_, discount]) => discount.amount > 0 || discount.label)
          .map(([shopName, discount]) => `
            <div class="flex justify-between items-center ${discount.amount > 0 ? 'text-green-700' : 'text-gray-500'}">
              <span>${shopName}: ${discount.label}</span>
              ${discount.amount > 0 ? `<span class="font-bold">-${discount.amount}฿</span>` : ''}
            </div>
          `).join('');
      } else {
        discountDetails.classList.add('hidden');
      }

      // Update cart summary with percentages
      const needsSum = cart.filter(c => c.type === 'need').reduce((sum, item) => sum + item.price, 0);
      const wantsSum = cart.filter(c => c.type === 'want').reduce((sum, item) => sum + item.price, 0);
      
      const needsPercent = budget > 0 ? ((needsSum / budget) * 100).toFixed(1) : 0;
      const wantsPercent = budget > 0 ? ((wantsSum / budget) * 100).toFixed(1) : 0;
      const savingsPercent = budget > 0 ? ((remaining / budget) * 100).toFixed(1) : 0;
      
      needsTotal.textContent = needsSum + ' บาท';
      wantsTotal.textContent = wantsSum + ' บาท';
      document.getElementById('needs-percent').textContent = `(${needsPercent}%)`;
      document.getElementById('wants-percent').textContent = `(${wantsPercent}%)`;
      document.getElementById('savings-amount').textContent = remaining + ' บาท';
      document.getElementById('savings-percent').textContent = `(${savingsPercent}%)`;

      // Render cart items
      if (cart.length === 0) {
        cartItems.innerHTML = '<p class="text-gray-400 text-center py-8">ยังไม่มีสินค้าในตะกร้า</p>';
        cartSummary.classList.add('hidden');
        checkoutBtn.disabled = true;
      } else {
        cartSummary.classList.remove('hidden');
        checkoutBtn.disabled = false;
        
        cartItems.innerHTML = cart.map(item => `
          <div class="cart-item bg-gray-50 rounded-lg p-2 flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="text-xl">${item.emoji}</span>
              <div>
                <p class="font-medium text-sm">${item.name}</p>
                <span class="${item.type === 'need' ? 'text-red-500' : 'text-purple-500'} text-xs">
                  ${item.type === 'need' ? '📌 จำเป็น' : '💭 อยากได้'}
                </span>
              </div>
            </div>
            <div class="flex items-center gap-2">
              <span class="font-bold text-orange-600">${item.price}฿</span>
              <button class="remove-btn w-6 h-6 bg-red-100 text-red-500 rounded-full hover:bg-red-200 transition-all text-sm" data-id="${item.id}">×</button>
            </div>
          </div>
        `).join('');

        // Add remove listeners
        document.querySelectorAll('.remove-btn').forEach(btn => {
          btn.addEventListener('click', () => {
            removeFromCart(parseInt(btn.dataset.id));
          });
        });
      }
    }

    function showBudgetWarning() {
      const warning = document.createElement('div');
      warning.className = 'fixed top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 bg-red-500 text-white px-6 py-4 rounded-xl shadow-2xl z-50 text-center';
      warning.innerHTML = `
        <p class="text-4xl mb-2">⚠️</p>
        <p class="font-bold text-lg">งบประมาณไม่พอ!</p>
        <p class="text-sm">ลองนำของบางอย่างออกจากตะกร้าก่อนนะ</p>
      `;
      document.body.appendChild(warning);
      setTimeout(() => warning.remove(), 2000);
    }

    function updateCompareSection() {
      const compareGroups = {};
      products.forEach(p => {
        if (p.compareGroup) {
          if (!compareGroups[p.compareGroup]) {
            compareGroups[p.compareGroup] = [];
          }
          compareGroups[p.compareGroup].push(p);
        }
      });

      const comparableItems = Object.entries(compareGroups).filter(([_, items]) => items.length > 1);
      
      if (comparableItems.length > 0) {
        compareSection.classList.remove('hidden');
        document.getElementById('compare-items').innerHTML = comparableItems.slice(0, 3).map(([group, items]) => {
          const minPrice = Math.min(...items.map(p => p.price));
          return `
            <div class="compare-highlight rounded-xl p-4">
              <h4 class="font-bold text-blue-700 mb-2 flex items-center gap-2">
                <span class="text-xl">${items[0].emoji}</span>
                ${items[0].name}
              </h4>
              <div class="space-y-2">
                ${items.map(item => `
                  <div class="flex justify-between items-center ${item.price === minPrice ? 'bg-green-100 rounded-lg p-2' : 'p-2'}">
                    <span class="text-sm text-gray-600">${item.shopName}</span>
                    <span class="font-bold ${item.price === minPrice ? 'text-green-600' : 'text-gray-700'}">
                      ${item.price} บาท ${item.price === minPrice ? '✨' : ''}
                    </span>
                  </div>
                `).join('')}
              </div>
            </div>
          `;
        }).join('');
      }
    }

    function updateStep(step) {
      if (step > currentStep) {
        currentStep = step;
        document.querySelectorAll('.step-indicator').forEach(indicator => {
          const s = parseInt(indicator.dataset.step);
          if (s < currentStep) {
            indicator.classList.remove('active');
            indicator.classList.add('completed');
          } else if (s === currentStep) {
            indicator.classList.add('active');
            indicator.classList.remove('completed');
          } else {
            indicator.classList.remove('active', 'completed');
          }
        });

        const labels = ['ขั้นที่ 1: สำรวจตลาด', 'ขั้นที่ 2: วางแผนซื้อ', 'ขั้นที่ 3: เปรียบเทียบราคา', 'ขั้นที่ 4: สรุปผล'];
        document.getElementById('step-label').textContent = labels[currentStep - 1];
      }
    }

    function checkout() {
      updateStep(4);
      
      const subtotal = cart.reduce((sum, item) => sum + item.price, 0);
      const totalDiscount = getTotalDiscount();
      const spent = subtotal - totalDiscount;
      const remaining = budget - spent;

      // Render purchased items
      document.getElementById('purchased-list').innerHTML = cart.map(item => `
        <div class="flex justify-between items-center bg-white rounded-lg p-2">
          <div class="flex items-center gap-2">
            <span>${item.emoji}</span>
            <span class="font-medium text-sm">${item.name}</span>
            <span class="${item.type === 'need' ? 'need-tag' : 'want-tag'} text-white text-xs px-1.5 py-0.5 rounded-full">
              ${item.type === 'need' ? 'N' : 'W'}
            </span>
          </div>
          <span class="font-bold text-orange-600">${item.price}฿</span>
        </div>
      `).join('');

      // Show discount section if applicable
      const summaryDiscountSection = document.getElementById('summary-discount-section');
      if (totalDiscount > 0) {
        summaryDiscountSection.classList.remove('hidden');
        document.getElementById('summary-subtotal').textContent = subtotal + ' บาท';
        document.getElementById('summary-discount').textContent = '-' + totalDiscount + ' บาท';
      } else {
        summaryDiscountSection.classList.add('hidden');
      }

      document.getElementById('final-total').textContent = spent + ' บาท';
      document.getElementById('final-remaining').textContent = remaining + ' บาท';

      // Calculate badges
      const badges = [];
      if (remaining >= 100) badges.push({ emoji: '💰', name: 'นักออมเงิน', desc: 'เหลือเงินมากกว่า 100 บาท' });
      if (cart.filter(c => c.type === 'need').length > cart.filter(c => c.type === 'want').length) {
        badges.push({ emoji: '🎯', name: 'ซื้ออย่างมีสติ', desc: 'ซื้อของจำเป็นมากกว่าของอยากได้' });
      }
      if (cart.some(c => isCheapest(c))) badges.push({ emoji: '🔍', name: 'นักสืบราคา', desc: 'เลือกสินค้าราคาดีที่สุด' });
      if (totalDiscount > 0) badges.push({ emoji: '🎁', name: 'นักล่าโปรโมชั่น', desc: `ประหยัดได้ ${totalDiscount} บาท!` });
      if (cart.length <= 5 && spent <= 300) badges.push({ emoji: '⭐', name: 'ช้อปอย่างฉลาด', desc: 'ซื้อไม่เยอะและประหยัด' });
      if (remaining >= 200) badges.push({ emoji: '🏆', name: 'เศรษฐีน้อย', desc: 'เหลือเงินมากกว่า 200 บาท!' });

      document.getElementById('badges').innerHTML = badges.length > 0 
        ? badges.map(b => `
            <div class="bg-gradient-to-br from-amber-100 to-yellow-100 rounded-xl p-3 text-center border-2 border-amber-300">
              <span class="text-3xl block mb-1">${b.emoji}</span>
              <p class="font-bold text-amber-800 text-sm">${b.name}</p>
              <p class="text-xs text-amber-600">${b.desc}</p>
            </div>
          `).join('')
        : '<p class="text-gray-500">ลองปรับปรุงการช้อปปิ้งเพื่อรับเหรียญรางวัล!</p>';

      summarySection.classList.remove('hidden');
      summarySection.scrollIntoView({ behavior: 'smooth' });
    }

    function resetGame() {
      cart = [];
      currentStep = 1;
      updateCart();
      renderProducts();
      summarySection.classList.add('hidden');
      document.getElementById('reason-input').value = '';
      document.getElementById('learning-input').value = '';
      document.querySelectorAll('.step-indicator').forEach(indicator => {
        indicator.classList.remove('active', 'completed');
        if (indicator.dataset.step === '1') indicator.classList.add('active');
      });
      document.getElementById('step-label').textContent = 'ขั้นที่ 1: สำรวจตลาด';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // Tab functionality
    document.querySelectorAll('.tab-btn').forEach(tab => {
      tab.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(t => t.classList.remove('active'));
        tab.classList.add('active');
        currentShop = tab.dataset.shop;
        renderProducts();
        if (currentShop !== 'all') updateStep(3);
      });
    });

    // Button listeners
    checkoutBtn.addEventListener('click', checkout);
    clearCartBtn.addEventListener('click', () => {
      cart = [];
      updateCart();
      renderProducts();
    });
    document.getElementById('restart-btn').addEventListener('click', resetGame);

    // Config change handler
    async function onConfigChange(newConfig) {
      config = { ...defaultConfig, ...newConfig };
      
      document.getElementById('main-title').textContent = config.app_title || defaultConfig.app_title;
      document.getElementById('teacher-name').textContent = 'ครูผู้สอน: ' + (config.teacher_name || defaultConfig.teacher_name);
      document.getElementById('budget-text').textContent = '💰 ' + (config.budget_label || defaultConfig.budget_label) + ': ';
    }

    // Initialize SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities: (cfg) => ({
          recolorables: [
            {
              get: () => cfg.primary_color || defaultConfig.primary_color,
              set: (value) => window.elementSdk.setConfig({ primary_color: value })
            },
            {
              get: () => cfg.secondary_color || defaultConfig.secondary_color,
              set: (value) => window.elementSdk.setConfig({ secondary_color: value })
            },
            {
              get: () => cfg.text_color || defaultConfig.text_color,
              set: (value) => window.elementSdk.setConfig({ text_color: value })
            },
            {
              get: () => cfg.accent_color || defaultConfig.accent_color,
              set: (value) => window.elementSdk.setConfig({ accent_color: value })
            },
            {
              get: () => cfg.bg_color || defaultConfig.bg_color,
              set: (value) => window.elementSdk.setConfig({ bg_color: value })
            }
          ],
          borderables: [],
          fontEditable: undefined,
          fontSizeable: undefined
        }),
        mapToEditPanelValues: (cfg) => new Map([
          ['app_title', cfg.app_title || defaultConfig.app_title],
          ['teacher_name', cfg.teacher_name || defaultConfig.teacher_name],
          ['budget_label', cfg.budget_label || defaultConfig.budget_label]
        ])
      });
    }

    // Initialize
    renderProducts();
    updateCart();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9bf6e53ae2967336',t:'MTc2ODY2Mzg0NC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
