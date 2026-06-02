<script setup>
import { ref, computed } from 'vue'

const menuData = ref([
  {
    category: "អាម៉ុក (Amok)",
    items: [
      { name: "អាម៉ុកត្រី", price: "១២,០០០ រៀល" },
      { name: "អាម៉ុកគ្រឿងសមុទ្រក្នុងផ្លែដូងស្រស់", price: "២០,០០០ រៀល" },
      { name: "អាម៉ុកខ្យងស្រែក្នុងសំបកខ្យង", price: "១២,០០០ រៀល" },
      { name: "អាម៉ុកសាច់ជ្រូកបីជាន់", price: "១០,០០០ រៀល" },
      { name: "អាម៉ុកប្រហិតត្រីស្អាតចំហុយ", price: "១២,០០០ រៀល" },
      { name: "អាម៉ុកសាច់មាន់ស្រែ", price: "១២,០០០ រៀល" },
      { name: "អាម៉ុកសាច់ទាកាប៉ា", price: "១៥,០០០ រៀល" }
    ]
  },
  {
    category: "សម្លរស្ងោរ (Clear Soups)",
    items: [
      { name: "ស្ងោរជ្រក់មាន់ស្រែស្លឹកក្រូចសើច", price: "១៥,០០០ រៀល" },
      { name: "ស្ងោរម្រះញាត់សាច់ជ្រូកមីសួរ", price: "១៥,០០០ រៀល" },
      { name: "ស្ងោរម៉ាំង៉ូវសាច់មាន់ស្រែ", price: "១៥,០០០ រៀល" },
      { name: "ស្ងោរជ្រក់ត្រីរស់ទឹកក្រូចឆ្មារ", price: "១២,០០០ រៀល" },
      { name: "ស្ងោរផ្កាខាត់ណាជាមួយប្រហិតត្រីស្អាត", price: "១០,០០០ រៀល" },
      { name: "ស្ងោរត្រឡាចឆ្អឹងជំនីជ្រូក", price: "១២,០០០ រៀល" },
      { name: "ស្ងោរជ្រក់គ្រឿងក្នុងគោ", price: "១៥,០០០ រៀល" }
    ]
  },
  {
    category: "ម្ហូបឆា (Stir-fried Dishes)",
    items: [
      { name: "ឆាឡុកឡាក់សាច់គោភ្នំពេញ", price: "១៥,០០០ រៀល" },
      { name: "ឆាពងទាកូនជូរអែមអំពិលទុំ", price: "១២,០០០ រៀល" },
      { name: "ឆាជូរអែមសាច់ជ្រូកបំពងស្រួយ", price: "១៣,០០០ រៀល" },
      { name: "ឆាខាត់ណាទឹកប្រេងខ្យងសាច់គោ", price: "១២,០០០ រៀល" },
      { name: "ឆាត្រកួនទឹកប្រេងខ្យងសាច់ជ្រូក", price: "១២,០០០ រៀល" },
      { name: "ឆាសាច់គោក្រសាំងទៀប", price: "១៥,០០០ រៀល" }
    ]
  },
  {
    category: "ម្ហូបអាំង ដុត និងបំពង (Grilled, Roasted & Fried)",
    items: [
      { name: "មាន់ដុតទឹកឃ្មុំ", price: "២០,០០០ រៀល" },
      { name: "ត្រីដុតបំពង់ឫស្សី", price: "១៣,០០០ រៀល" },
      { name: "មាន់ដុតដីឥដ្ឋ", price: "១៥,០០០ រៀល" },
      { name: "សាច់គោអាំងទឹកអំពិលទុំ/ទឹកប្រហុក", price: "២០,០០០ រៀល" },
      { name: "ព្រុយត្រីប្រាអាំងទឹកត្រីកោះកុង", price: "១២,០០០ រៀល" },
      { name: "ក្រូចបំពងគុលស្លឹកគ្រៃ", price: "១៣,០០០ រៀល" }
    ]
  },
  {
    category: "ម្ហូបគ្រឿងសមុទ្រ (Seafood)",
    items: [
      { name: "បង្កងបំពងខ្ទឹមស", price: "២០,០០០ រៀល" },
      { name: "ចង្កាអាំងអំបិលម្ទេស", price: "១០,០០០ រៀល" },
      { name: "បង្កងឆាពងទាប្រៃ", price: "២០,០០០ រៀល" },
      { name: "បង្កងអប់មីសួរ", price: "២០,០០០ រៀល" },
      { name: "ញាំស្វាយគ្រឿងសមុទ្រ", price: "១៥,០០០ រៀល" }
    ]
  },
  {
    category: "បង្អែមខ្មែរ (Khmer Desserts)",
    items: [
      { name: "បង្អែមចេកខ្ទះដំឡូងជ្វា", price: "៤,០០០ រៀល" },
      { name: "នំអន្សមចេកអាំងស្លឹកចេកក្រអូប", price: "៣,០០០ រៀល" },
      { name: "បង្អែមលតទឹកខ្ទះដូង", price: "៤,០០០ រៀល" },
      { name: "នំត្នោតដូងខ្វះ", price: "៥,០០០ រៀល" },
      { name: "បង្អែមដួង", price: "៤,០០០ រៀល" }
    ]
  }
])

const selectedCategory = ref('all')

const categories = computed(() => {
  return menuData.value.map(group => group.category)
})

const filteredMenu = computed(() => {
  if (selectedCategory.value === 'all') {
    return menuData.value
  }
  return menuData.value.filter(group => group.category === selectedCategory.value)
})

const categoryIcons = {
  "អាម៉ុក (Amok)": "🍛",
  "សម្លរស្ងោរ (Clear Soups)": "🍲",
  "ម្ហូបឆា (Stir-fried Dishes)": "🥘",
  "ម្ហូបអាំង ដុត និងបំពង (Grilled, Roasted & Fried)": "🔥",
  "ម្ហូបគ្រឿងសមុទ្រ (Seafood)": "🦐",
  "បង្អែមខ្មែរ (Khmer Desserts)": "🍮"
}

function getCategoryIcon(category) {
  return categoryIcons[category] || "🍽️"
}

function getCategoryShortName(category) {
  return category.split('(')[0].trim()
}

function selectCategory(category) {
  selectedCategory.value = category
}
</script>

<template>
  <div class="app">
    <!-- ===== DECORATIVE TOP BAR ===== -->
    <div class="top-bar">
      <div class="top-bar__pattern"></div>
    </div>

    <!-- ===== HERO / HEADER SECTION ===== -->
    <header id="hero" class="hero">
      <div class="hero__bg-pattern"></div>
      <div class="hero__content">
        <div class="hero__badge">
          <span class="hero__badge-icon"><img src="./assets/s-logo.png" alt="Restaurant Logo"></span>
        </div>
        <div class="hero__ornament hero__ornament--top">✦ ✦ ✦</div>
        <h1 class="hero__title">
          <span class="hero__title-khmer">រសឯក</span>
          <span class="hero__title-en">RESTAURANT</span>
        </h1>
        <div class="hero__ornament hero__ornament--bottom">─── ✦ ───</div>
        <p class="hero__subtitle">សិល្បៈម្ហូបខ្មែរបុរាណ</p>
        <div class="hero__divider">
          <span class="hero__divider-line"></span>
          <span class="hero__divider-diamond">◆</span>
          <span class="hero__divider-line"></span>
        </div>
        <p class="hero__description">
          សិល្បៈនៃការចម្អិនអាហារខ្មែរ គឺជាកេរដំណែលវប្បធម៌ដ៏មានតម្លៃមហាសាល ដែលបានដក់ជាប់ក្នុងបេះដូង និងអត្តសញ្ញាណជាតិជារៀងដរាបមក។ ក្នុងគោលបំណងលើកកម្ពស់ នឹងថែរក្សានូវទម្រង់រសជាតិដ៏វិសេសវិសាលនេះ ភោជនីយដ្ឋាន «រសឯក» ត្រូវបានបង្កើតឡើងប្រកបដោយក្តីប្តេជ្ញាចិត្តខ្ពស់។ នៅក្នុងសៀវភៅបញ្ជីមុខម្ហូបនេះ លោកអ្នកនឹងបានជួបជុំជាមួយមុខម្ហូបខ្មែរបុរាណ និងមុខម្ហូបប្រចាំហាងជាច្រើនប្រភេទ ដែលចម្អិនដោយមេចុងភៅជំនាញៗ។
        </p>
        <a href="#menu" class="hero__cta">
          <span>មើលបញ្ជីមុខម្ហូប</span>
          <span class="hero__cta-arrow">↓</span>
        </a>
      </div>
      <div class="hero__scroll-indicator">
        <div class="hero__scroll-dot"></div>
      </div>
    </header>

    <!-- ===== MENU SECTION ===== -->
    <section id="menu" class="menu-section">
      <div class="menu-section__container">
        <div class="section-header">
          <span class="section-header__icon">📜</span>
          <h2 class="section-header__title">បញ្ជីមុខម្ហូប</h2>
          <p class="section-header__subtitle">Our Menu</p>
          <div class="section-header__line">
            <span></span>
            <span class="section-header__diamond">◆</span>
            <span></span>
          </div>
        </div>

        <!-- Category Filter -->
        <div class="filter">
          <div class="filter__wrapper">
            <button
              class="filter__btn"
              :class="{ 'filter__btn--active': selectedCategory === 'all' }"
              @click="selectCategory('all')"
            >
              <span class="filter__btn-icon">🍽️</span>
              <span class="filter__btn-text">ទាំងអស់</span>
              <span class="filter__btn-en">All</span>
            </button>
            <button
              v-for="cat in categories"
              :key="cat"
              class="filter__btn"
              :class="{ 'filter__btn--active': selectedCategory === cat }"
              @click="selectCategory(cat)"
            >
              <span class="filter__btn-icon">{{ getCategoryIcon(cat) }}</span>
              <span class="filter__btn-text">{{ getCategoryShortName(cat) }}</span>
            </button>
          </div>
        </div>

        <!-- Menu Categories & Items -->
        <div class="menu-categories">
          <div
            v-for="group in filteredMenu"
            :key="group.category"
            class="menu-group"
          >
            <div class="menu-group__header">
              <span class="menu-group__icon">{{ getCategoryIcon(group.category) }}</span>
              <h3 class="menu-group__title">{{ group.category }}</h3>
              <span class="menu-group__count">{{ group.items.length }} មុខម្ហូប</span>
            </div>
            <div class="menu-grid">
              <div
                v-for="(item, index) in group.items"
                :key="item.name"
                class="menu-card"
                :style="{ animationDelay: `${index * 0.06}s` }"
              >
                <div class="menu-card__inner">
                  <div class="menu-card__accent"></div>
                  <div class="menu-card__content">
                    <div class="menu-card__number">{{ String(index + 1).padStart(2, '0') }}</div>
                    <h4 class="menu-card__name">{{ item.name }}</h4>
                    <div class="menu-card__separator">
                      <span></span>
                    </div>
                    <div class="menu-card__price">
                      <span class="menu-card__price-label">តម្លៃ</span>
                      <span class="menu-card__price-value">{{ item.price }}</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===== FOOTER / CREDITS SECTION ===== -->
    <footer class="footer">
      <div class="footer__pattern"></div>
      <div class="footer__content">
        <div class="footer__brand">
          <span class="footer__logo"><img src="./assets/s-logo.png" alt="Restaurant Logo"></span>
          <h2 class="footer__title">រសឯក RESTAURANT</h2>
          <p class="footer__tagline">សិល្បៈម្ហូបខ្មែរបុរាណ</p>
        </div>
        <div class="footer__divider"></div>
        <div class="footer__credits">
          <p class="footer__credits-text">
            រៀបចំដោយ៖ <strong>ក្រុមASK4</strong> | សាស្ត្រាចារ្យ៖ <strong>សុងម៉េង ជើង</strong> | និស្សិត៖ <strong>នក់ផាន់នី វឌ្ឍនា</strong> (ឆ្នាំទី ២ ឆមាសទី២)
          </p>
        </div>
        <div class="footer__bottom">
          <p>© {{ new Date().getFullYear() }} រសឯក Restaurant. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>

<style scoped>
/* ===================================================
   TOP BAR
   =================================================== */
.top-bar {
  height: 6px;
  background: linear-gradient(90deg,
    var(--clr-gold-dark),
    var(--clr-gold),
    var(--clr-gold-light),
    var(--clr-gold),
    var(--clr-gold-dark)
  );
  position: relative;
  z-index: 100;
}

/* ===================================================
   HERO SECTION
   =================================================== */
.hero {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  background: linear-gradient(160deg, var(--clr-green-deep) 0%, #153325 40%, var(--clr-green-dark) 70%, #1a4430 100%);
  overflow: hidden;
  padding: var(--space-xl);
}

.hero__bg-pattern {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(circle at 20% 50%, rgba(212, 168, 67, 0.06) 0%, transparent 50%),
    radial-gradient(circle at 80% 20%, rgba(212, 168, 67, 0.04) 0%, transparent 40%),
    radial-gradient(circle at 50% 80%, rgba(64, 145, 108, 0.08) 0%, transparent 50%);
  animation: bgShimmer 8s ease-in-out infinite alternate;
}

@keyframes bgShimmer {
  0% { opacity: 0.7; }
  100% { opacity: 1; }
}

.hero__content {
  text-align: center;
  max-width: 800px;
  position: relative;
  z-index: 2;
  animation: fadeInUp 1s ease-out;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero__badge {
  margin-bottom: var(--space-lg);
}

.hero__badge-icon {
  font-size: 3.5rem;
  display: inline-block;
  animation: gentleFloat 3s ease-in-out infinite;
  filter: drop-shadow(0 4px 12px rgba(212, 168, 67, 0.3));
}

@keyframes gentleFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.hero__ornament {
  color: var(--clr-gold);
  font-size: 1rem;
  letter-spacing: 0.5em;
  opacity: 0.7;
  margin: var(--space-sm) 0;
}

.hero__title {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--space-xs);
  margin: var(--space-md) 0;
}

.hero__title-khmer {
  font-family: var(--ff-khmer);
  font-size: clamp(3rem, 8vw, 5.5rem);
  font-weight: 700;
  color: var(--clr-gold);
  text-shadow: 0 2px 20px rgba(212, 168, 67, 0.3);
  line-height: 1.2;
  letter-spacing: 0.05em;
}

.hero__title-en {
  font-family: var(--ff-display);
  font-size: clamp(1rem, 3vw, 1.8rem);
  font-weight: 400;
  color: var(--clr-gold-light);
  letter-spacing: 0.6em;
  text-transform: uppercase;
  opacity: 0.85;
}

.hero__subtitle {
  color: rgba(240, 217, 140, 0.7);
  font-size: 1.1rem;
  font-weight: 300;
  letter-spacing: 0.15em;
  margin-top: var(--space-sm);
}

.hero__divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-md);
  margin: var(--space-xl) auto;
  max-width: 300px;
}

.hero__divider-line {
  flex: 1;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--clr-gold), transparent);
}

.hero__divider-diamond {
  color: var(--clr-gold);
  font-size: 0.7rem;
  opacity: 0.8;
}

.hero__description {
  color: var(--clr-text-light);
  font-size: 1rem;
  line-height: 2;
  max-width: 650px;
  margin: 0 auto var(--space-2xl);
  opacity: 0.85;
  font-weight: 300;
  text-align: justify;
}

.hero__cta {
  display: inline-flex;
  align-items: center;
  gap: var(--space-sm);
  padding: var(--space-md) var(--space-2xl);
  background: linear-gradient(135deg, var(--clr-gold-dark), var(--clr-gold));
  color: var(--clr-green-deep);
  font-family: var(--ff-khmer);
  font-size: 1rem;
  font-weight: 600;
  border-radius: 50px;
  transition: all var(--transition-normal);
  box-shadow: 0 4px 20px rgba(212, 168, 67, 0.3);
  text-decoration: none;
}

.hero__cta:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(212, 168, 67, 0.4);
  background: linear-gradient(135deg, var(--clr-gold), var(--clr-gold-light));
}

.hero__cta-arrow {
  font-size: 1.2rem;
  animation: bounceDown 1.5s ease-in-out infinite;
}

@keyframes bounceDown {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(4px); }
}

.hero__scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  width: 24px;
  height: 40px;
  border: 2px solid rgba(212, 168, 67, 0.4);
  border-radius: 12px;
  display: flex;
  justify-content: center;
  padding-top: 6px;
}

.hero__scroll-dot {
  width: 4px;
  height: 8px;
  background: var(--clr-gold);
  border-radius: 2px;
  animation: scrollPulse 2s ease-in-out infinite;
}

@keyframes scrollPulse {
  0%, 100% { transform: translateY(0); opacity: 1; }
  50% { transform: translateY(12px); opacity: 0.3; }
}

/* ===================================================
   MENU SECTION
   =================================================== */
.menu-section {
  padding: var(--space-3xl) var(--space-xl);
  background: var(--clr-bg);
  position: relative;
}

.menu-section__container {
  max-width: 1200px;
  margin: 0 auto;
}

/* Section Header */
.section-header {
  text-align: center;
  margin-bottom: var(--space-3xl);
}

.section-header__icon {
  font-size: 2.5rem;
  display: block;
  margin-bottom: var(--space-md);
}

.section-header__title {
  font-family: var(--ff-khmer);
  font-size: clamp(2rem, 5vw, 2.8rem);
  font-weight: 700;
  color: var(--clr-green-deep);
  margin-bottom: var(--space-xs);
}

.section-header__subtitle {
  font-family: var(--ff-display);
  font-size: 1rem;
  color: var(--clr-text-muted);
  letter-spacing: 0.3em;
  text-transform: uppercase;
  font-weight: 400;
}

.section-header__line {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-sm);
  margin-top: var(--space-lg);
}

.section-header__line span:first-child,
.section-header__line span:last-child {
  display: block;
  width: 60px;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--clr-gold), transparent);
}

.section-header__diamond {
  color: var(--clr-gold);
  font-size: 0.6rem;
}

/* ===================================================
   FILTER BUTTONS
   =================================================== */
.filter {
  margin-bottom: var(--space-3xl);
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}

.filter::-webkit-scrollbar {
  display: none;
}

.filter__wrapper {
  display: flex;
  gap: var(--space-sm);
  justify-content: center;
  flex-wrap: wrap;
  padding: var(--space-xs);
}

.filter__btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: var(--space-sm) var(--space-lg);
  border: 2px solid var(--clr-border);
  background: var(--clr-bg-card);
  border-radius: var(--radius-lg);
  cursor: pointer;
  transition: all var(--transition-normal);
  min-width: 100px;
  font-family: var(--ff-khmer);
  position: relative;
  overflow: hidden;
}

.filter__btn::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, var(--clr-green-deep), var(--clr-green-mid));
  opacity: 0;
  transition: opacity var(--transition-normal);
}

.filter__btn:hover {
  border-color: var(--clr-green-light);
  transform: translateY(-2px);
  box-shadow: 0 4px 16px var(--clr-shadow);
}

.filter__btn--active {
  border-color: var(--clr-green-deep);
  box-shadow: 0 4px 20px rgba(26, 60, 42, 0.15);
}

.filter__btn--active::before {
  opacity: 1;
}

.filter__btn-icon {
  font-size: 1.5rem;
  position: relative;
  z-index: 1;
  transition: transform var(--transition-normal);
}

.filter__btn:hover .filter__btn-icon {
  transform: scale(1.15);
}

.filter__btn-text {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--clr-text-primary);
  position: relative;
  z-index: 1;
  transition: color var(--transition-normal);
  white-space: nowrap;
}

.filter__btn-en {
  font-size: 0.65rem;
  color: var(--clr-text-muted);
  position: relative;
  z-index: 1;
  font-family: var(--ff-display);
  letter-spacing: 0.1em;
  transition: color var(--transition-normal);
}

.filter__btn--active .filter__btn-text,
.filter__btn--active .filter__btn-en {
  color: #ffffff;
}

/* ===================================================
   MENU GROUPS
   =================================================== */
.menu-categories {
  display: flex;
  flex-direction: column;
  gap: var(--space-3xl);
}

.menu-group__header {
  display: flex;
  align-items: center;
  gap: var(--space-md);
  margin-bottom: var(--space-xl);
  padding-bottom: var(--space-md);
  border-bottom: 2px solid var(--clr-border);
  flex-wrap: wrap;
}

.menu-group__icon {
  font-size: 2rem;
  width: 56px;
  height: 56px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, var(--clr-green-pale), #d4edda);
  border-radius: var(--radius-md);
  flex-shrink: 0;
}

.menu-group__title {
  font-family: var(--ff-khmer);
  font-size: clamp(1.2rem, 3vw, 1.6rem);
  font-weight: 700;
  color: var(--clr-green-deep);
  flex: 1;
  min-width: 0;
}

.menu-group__count {
  font-size: 0.8rem;
  color: var(--clr-text-muted);
  background: var(--clr-bg-section);
  padding: 4px 14px;
  border-radius: 20px;
  white-space: nowrap;
}

/* ===================================================
   MENU GRID & CARDS
   =================================================== */
.menu-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: var(--space-lg);
}

.menu-card {
  animation: cardFadeIn 0.5s ease-out forwards;
  opacity: 0;
}

@keyframes cardFadeIn {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.menu-card__inner {
  background: var(--clr-bg-card);
  border: 1px solid var(--clr-border);
  border-radius: var(--radius-md);
  overflow: hidden;
  transition: all var(--transition-normal);
  position: relative;
  height: 100%;
}

.menu-card__inner:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 32px rgba(26, 60, 42, 0.1);
  border-color: var(--clr-green-light);
}

.menu-card__accent {
  height: 4px;
  background: linear-gradient(90deg, var(--clr-green-mid), var(--clr-gold));
  transition: height var(--transition-normal);
}

.menu-card__inner:hover .menu-card__accent {
  height: 5px;
}

.menu-card__content {
  padding: var(--space-lg);
}

.menu-card__number {
  font-family: var(--ff-display);
  font-size: 0.75rem;
  color: var(--clr-gold);
  font-weight: 600;
  letter-spacing: 0.1em;
  margin-bottom: var(--space-xs);
}

.menu-card__name {
  font-family: var(--ff-khmer);
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--clr-text-primary);
  line-height: 1.6;
  margin-bottom: var(--space-sm);
}

.menu-card__separator span {
  display: block;
  width: 40px;
  height: 2px;
  background: linear-gradient(90deg, var(--clr-gold), transparent);
  margin-bottom: var(--space-sm);
  transition: width var(--transition-normal);
}

.menu-card__inner:hover .menu-card__separator span {
  width: 60px;
}

.menu-card__price {
  display: flex;
  align-items: baseline;
  gap: var(--space-xs);
}

.menu-card__price-label {
  font-size: 0.7rem;
  color: var(--clr-text-muted);
  font-weight: 400;
}

.menu-card__price-value {
  font-family: var(--ff-khmer);
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--clr-green-mid);
}

/* ===================================================
   FOOTER
   =================================================== */
.footer {
  background: linear-gradient(160deg, var(--clr-green-deep) 0%, #0f2b1a 100%);
  color: var(--clr-text-light);
  position: relative;
  overflow: hidden;
}

.footer__pattern {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(circle at 30% 70%, rgba(212, 168, 67, 0.04) 0%, transparent 50%);
}

.footer__content {
  position: relative;
  z-index: 1;
  max-width: 800px;
  margin: 0 auto;
  padding: var(--space-3xl) var(--space-xl);
  text-align: center;
}

.footer__brand {
  margin-bottom: var(--space-xl);
}

.footer__logo {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  margin: 0 auto var(--space-md);
}

.footer__title {
  font-family: var(--ff-khmer);
  font-size: 1.8rem;
  font-weight: 700;
  color: var(--clr-gold);
  margin-bottom: var(--space-xs);
}

.footer__tagline {
  color: rgba(240, 217, 140, 0.6);
  font-size: 0.9rem;
  letter-spacing: 0.15em;
  font-weight: 300;
}

.footer__divider {
  width: 80px;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--clr-gold), transparent);
  margin: 0 auto var(--space-xl);
}

.footer__credits {
  margin-bottom: var(--space-xl);
}

.footer__credits-text {
  font-size: 0.9rem;
  line-height: 2;
  color: rgba(245, 241, 235, 0.7);
}

.footer__credits-text strong {
  color: var(--clr-gold-light);
  font-weight: 600;
}

.footer__bottom {
  padding-top: var(--space-lg);
  border-top: 1px solid rgba(212, 168, 67, 0.15);
}

.footer__bottom p {
  font-size: 0.8rem;
  color: rgba(245, 241, 235, 0.4);
  font-family: var(--ff-display);
  letter-spacing: 0.05em;
}

/* ===================================================
   RESPONSIVE: TABLET (max-width: 768px)
   =================================================== */
@media (max-width: 768px) {
  .hero {
    padding: var(--space-xl) var(--space-lg);
    min-height: 100svh;
  }

  .hero__description {
    font-size: 0.9rem;
    line-height: 1.9;
    text-align: center;
  }

  .hero__cta {
    padding: var(--space-sm) var(--space-xl);
    font-size: 0.9rem;
  }

  .hero__scroll-indicator {
    display: none;
  }

  .menu-section {
    padding: var(--space-2xl) var(--space-md);
  }

  .filter__wrapper {
    justify-content: flex-start;
    flex-wrap: nowrap;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    padding-bottom: var(--space-sm);
  }

  .filter__btn {
    min-width: 85px;
    padding: var(--space-sm) var(--space-md);
    flex-shrink: 0;
  }

  .menu-grid {
    grid-template-columns: 1fr;
    gap: var(--space-md);
  }

  .menu-group__header {
    flex-direction: column;
    align-items: flex-start;
    gap: var(--space-sm);
  }

  .footer__content {
    padding: var(--space-2xl) var(--space-md);
  }

  .footer__credits-text {
    font-size: 0.8rem;
  }
}

/* ===================================================
   RESPONSIVE: SMALL MOBILE (max-width: 480px)
   =================================================== */
@media (max-width: 480px) {
  .hero {
    padding: var(--space-lg) var(--space-md);
  }

  .hero__badge-icon {
    font-size: 2.5rem;
  }

  .hero__ornament {
    font-size: 0.8rem;
    letter-spacing: 0.3em;
  }

  .hero__subtitle {
    font-size: 0.9rem;
  }

  .hero__description {
    font-size: 0.85rem;
    line-height: 1.85;
  }

  .hero__cta {
    padding: var(--space-sm) var(--space-lg);
    font-size: 0.85rem;
    width: 100%;
    justify-content: center;
  }

  .section-header__title {
    font-size: 1.8rem;
  }

  .filter__btn {
    min-width: 75px;
    padding: var(--space-xs) var(--space-sm);
  }

  .filter__btn-icon {
    font-size: 1.2rem;
  }

  .filter__btn-text {
    font-size: 0.7rem;
  }

  .menu-card__content {
    padding: var(--space-md);
  }

  .menu-card__name {
    font-size: 0.95rem;
  }

  .footer__title {
    font-size: 1.4rem;
  }
}

/* ===================================================
   RESPONSIVE: LARGE DESKTOP (min-width: 1200px)
   =================================================== */
@media (min-width: 1200px) {
  .menu-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
