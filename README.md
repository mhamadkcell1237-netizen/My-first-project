<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BERBAROS — حجز موعد</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="style.css" />
</head>
<body>

  <div class="container">
    <div class="header">
      <div class="brand">BERBAROS</div>
      <div class="subtitle">احجز موعدك بكل سهولة</div>
    </div>

    <!-- نموذج الحجز -->
    <form id="bookingForm">
      <div class="form-group">
        <label for="customerName">الاسم</label>
        <input type="text" id="customerName" placeholder="اكتب اسمك الكامل" required />
      </div>

      <div class="form-group">
        <label for="customerPhone">رقم الهاتف</label>
        <input type="tel" id="customerPhone" placeholder="مثال: 70123456" required dir="ltr" style="text-align: right;" />
      </div>

      <div class="form-group">
        <label for="bookingDate">اليوم</label>
        <input type="date" id="bookingDate" required />
      </div>

      <div class="form-group">
        <label for="bookingTime">الوقت</label>
        <select id="bookingTime" required>
          <option value="">اختر الوقت...</option>
        </select>
        <div id="slotError" class="error-msg">عذراً، هذا الوقت محجوز بالفعل. اختر وقتاً آخر.</div>
      </div>

      <button type="submit" class="btn btn-primary" id="submitBtn">تأكيد الحجز</button>
    </form>

    <!-- شاشة التأكيد -->
    <div id="confirmationView" class="confirmation">
      <div class="check-icon">✓</div>
      <h2 style="font-size: 20px; margin-bottom: 6px;">تم تسجيل حجزك بنجاح!</h2>
      <p style="color: var(--muted); font-size: 13px;">تم قفل الموعد باسمك في الجدول</p>

      <div class="summary-box">
        <div class="summary-row">
          <span class="summary-label">الاسم</span>
          <span class="summary-value" id="sumName"></span>
        </div>
        <div class="summary-row">
          <span class="summary-label">رقم الهاتف</span>
          <span class="summary-value" id="sumPhone" dir="ltr"></span>
        </div>
        <div class="summary-row">
          <span class="summary-label">اليوم</span>
          <span class="summary-value" id="sumDate"></span>
        </div>
        <div class="summary-row">
          <span class="summary-label">الوقت</span>
          <span class="summary-value" id="sumTime"></span>
        </div>
      </div>

      <a id="whatsappLink" href="#" target="_blank" class="btn btn-whatsapp">إرسال عبر واتساب</a>
      <button type="button" id="newBookingBtn" class="btn btn-secondary">حجز جديد</button>
    </div>

    <div class="footer-link">
      <button type="button" id="openAdminBtn">إدارة الحجوزات</button>
    </div>
  </div>

  <!-- نافذة إدارة الحجوزات -->
  <div class="modal-backdrop" id="adminModal">
    <div class="modal">
      <div class="modal-header">
        <h3>إدارة الحجوزات</h3>
        <button type="button" class="close-btn" id="closeAdminBtn">&times;</button>
      </div>
      <div class="form-group">
        <label for="adminDate">عرض حجوزات يوم:</label>
        <input type="date" id="adminDate" />
      </div>
      <div id="adminBookingsList"></div>
    </div>
  </div>

  <script src="app.js"></script>
</body>
</html>

