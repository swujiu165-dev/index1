* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: "Hiragino Kaku Gothic ProN", "Yu Gothic", Meiryo, sans-serif;
  color: #222;
  line-height: 1.8;
  background: #ffffff;
}

img {
  width: 100%;
  display: block;
}

a {
  text-decoration: none;
  color: inherit;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 20px;
}

.header {
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.95);
  border-bottom: 1px solid #e5e5e5;
  z-index: 1000;
}

.header-inner {
  height: 78px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logo {
  font-size: 24px;
  margin: 0;
  font-weight: 700;
  color: #1d3557;
}

.nav {
  display: flex;
  gap: 24px;
  align-items: center;
}

.nav a {
  font-size: 14px;
  color: #333;
}

.nav-cta {
  background: #1d3557;
  color: #fff !important;
  padding: 10px 18px;
  border-radius: 999px;
}

.hero {
  background-image: url("sogo.jpg");
  background-size: cover;
  background-position: center;
  min-height: 620px;
}

.hero-overlay {
  background: rgba(0, 0, 0, 0.45);
  min-height: 620px;
  display: flex;
  align-items: center;
}

.hero-content {
  color: #fff;
  max-width: 700px;
}

.hero-subtitle {
  font-size: 16px;
  letter-spacing: 1px;
  margin-bottom: 12px;
}

.hero h2 {
  font-size: 52px;
  line-height: 1.3;
  margin: 0 0 20px;
}

.hero-text {
  font-size: 18px;
  margin-bottom: 28px;
}

.btn {
  display: inline-block;
  background: #d4a373;
  color: #fff;
  padding: 14px 28px;
  border-radius: 999px;
  font-weight: bold;
  transition: 0.3s;
}

.btn:hover {
  opacity: 0.85;
}

.section {
  padding: 90px 0;
}

.bg-light {
  background: #f8f9fb;
}

.section-heading {
  text-align: center;
  margin-bottom: 50px;
}

.section-heading.left {
  text-align: left;
}

.section-en {
  color: #c08b5c;
  font-size: 13px;
  letter-spacing: 2px;
  margin-bottom: 10px;
  font-weight: bold;
}

.section-heading h2 {
  font-size: 34px;
  margin: 0;
  color: #1d3557;
}

.cards {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.card {
  flex: 1;
  min-width: 280px;
  background: #fff;
  padding: 30px;
  border-radius: 18px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
}

.card h3 {
  margin-top: 0;
  color: #1d3557;
  font-size: 22px;
}

.teacher-box {
  display: flex;
  gap: 40px;
  align-items: center;
  flex-wrap: wrap;
}

.teacher-image {
  flex: 1;
  min-width: 300px;
}

.teacher-image img {
  border-radius: 20px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}

.teacher-text {
  flex: 1;
  min-width: 300px;
}

.teacher-text h3 {
  font-size: 30px;
  margin-top: 0;
  color: #1d3557;
}

.course-grid {
  display: flex;
  gap: 24px;
  flex-wrap: wrap;
}

.course-card {
  flex: 1;
  min-width: 280px;
  background: #fff;
  border: 1px solid #eee;
  border-radius: 18px;
  padding: 30px;
  box-shadow: 0 6px 18px rgba(0, 0, 0, 0.04);
}

.course-card h3 {
  margin-top: 0;
  color: #1d3557;
}

.time {
  font-weight: bold;
  color: #c08b5c;
}

.price-box {
  display: flex;
  gap: 24px;
  justify-content: center;
  flex-wrap: wrap;
}

.price-item {
  background: #fff;
  padding: 30px 40px;
  border-radius: 18px;
  min-width: 260px;
  text-align: center;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.06);
}

.price-item h3 {
  margin-top: 0;
  color: #1d3557;
}

.price {
  font-size: 28px;
  font-weight: bold;
  color: #c08b5c;
}

.schedule-text {
  text-align: center;
  margin-top: 30px;
  font-size: 16px;
}

.contact-section {
  background: linear-gradient(135deg, #1d3557, #274c77);
  color: #fff;
}

.contact-section .section-heading h2,
.contact-section .section-en {
  color: #fff;
}

.contact-box {
  text-align: center;
}

.contact-text {
  max-width: 700px;
  margin: 0 auto 30px;
}

.footer {
  background: #111;
  color: #fff;
  text-align: center;
  padding: 24px 0;
  font-size: 14px;
}

/* スマホ対応 */
@media (max-width: 768px) {
  .header-inner {
    flex-direction: column;
    justify-content: center;
    height: auto;
    padding: 16px 0;
    gap: 12px;
  }

  .nav {
    flex-wrap: wrap;
    justify-content: center;
    gap: 12px;
  }

  .hero {
    min-height: 500px;
  }

  .hero-overlay {
    min-height: 500px;
  }

  .hero h2 {
    font-size: 34px;
  }

  .hero-text {
    font-size: 16px;
  }

  .section {
    padding: 70px 0;
  }

  .section-heading h2 {
    font-size: 28px;
  }
}
