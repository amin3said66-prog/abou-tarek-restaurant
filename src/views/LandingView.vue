<template>
  <DefaultLayout class="landing-page">
    <section class="land-hero" aria-label="Hero">
      <video
        ref="heroVideoDesktop"
        class="hero-video hero-video-desktop"
        autoplay
        muted
        loop
        playsinline
        poster="/hero-bg.webp"
      >
        <source src="https://cdn.jsdelivr.net/gh/innovationscope/website-videos@main/promo_final_colored_horizontal_compressed.m4v" type="video/mp4" />
      </video>
      <video
        ref="heroVideoMobile"
        class="hero-video hero-video-mobile"
        autoplay
        muted
        loop
        playsinline
        poster="/hero-bg.webp"
      >
        <source src="https://cdn.jsdelivr.net/gh/innovationscope/website-videos@main/promo_final_colored_vertical_compressed.m4v" type="video/mp4" />
      </video>

      <div class="hero-gradient-overlay"></div>

      <div class="hero-content" :class="{ visible: heroVisible }">
        <p class="hero-welcome">{{ t('مرحبًا بكم في', 'Welcome to') }}</p>
        <h1 class="hero-empire">{{ t('إمبراطورية أبو طارق', 'The Empire of Abou Tarek') }}</h1>
      </div>
    </section>

    <section class="about-hero-section">
      <div class="about-hero-inner">
        <div class="about-char-wrap">
          <img src="/hero-section.webp" alt="" class="about-char-img" />
        </div>
        <p class="about-hero-eyebrow">{{ t('من نحن', 'About Us') }}</p>
        <h2 class="about-hero-title">{{ t('إمبراطورية الكشري المصري منذ الخمسينيات', 'Egypt\'s Koshary Empire Since the 1950s') }}</h2>
        <p class="about-hero-desc">{{ t(
          'في الخمسينيات، انطلقت قصة كشري أبو طارق من عربة صغيرة في شوارع وسط القاهرة. بوصفة سرية وحب أصيل لإطعام الناس، نجح أبو طارق في تحويل أكلة شعبية بسيطة إلى تجربة لا تُنسى. اليوم، يستقبل المطعم الأسطوري من 4 طوابق الزوار يومياً من كل أنحاء العالم.',
          'In the 1950s, Koshary Abou Tarek\'s story began with a small cart on the streets of Downtown Cairo. With a secret recipe and a genuine love for feeding people, Abou Tarek transformed a simple folk dish into an unforgettable experience. Today, the legendary 4-story restaurant welcomes visitors daily from all over the world.'
        ) }}</p>
        <router-link to="/about" class="about-hero-btn">
          {{ t('اقرأ أكثر', 'Read More') }}
        </router-link>
      </div>
      <div class="about-hero-dark"></div>
    </section>

    <div class="separator-desktop" aria-hidden="true">
      <div class="separator-masked"></div>
    </div>
    <div class="separator-mobile" aria-hidden="true">
      <img src="/separator.png" alt="" class="separator-mobile-img" />
    </div>

    <div class="featured-news-wrap">
      <article
        v-for="(article, idx) in featuredArticles"
        :key="article.id"
        class="featured-article"
        :class="`featured-article-${article.id}`"
      >
        <template v-if="idx % 2 === 0">
          <div class="featured-text">
            <h2 class="featured-title">{{ isAR ? article.titleAr : article.titleEn }}</h2>
            <p class="featured-desc">{{ isAR ? article.descAr : article.descEn }}</p>
            <router-link :to="article.link" class="featured-btn">
              {{ t('اقرأ أكثر', 'Read More') }}
            </router-link>
          </div>
          <div class="featured-image">
            <img :src="article.image" alt="" class="featured-img" />
          </div>
        </template>
        <template v-else>
          <div class="featured-image">
            <img :src="article.image" alt="" class="featured-img" />
          </div>
          <div class="featured-text">
            <h2 class="featured-title">{{ isAR ? article.titleAr : article.titleEn }}</h2>
            <p class="featured-desc">{{ isAR ? article.descAr : article.descEn }}</p>
            <router-link :to="article.link" class="featured-btn">
              {{ t('اقرأ أكثر', 'Read More') }}
            </router-link>
          </div>
        </template>
      </article>
    </div>

    <section class="news-section" aria-labelledby="news-heading">
      <div class="news-inner">
        <div class="news-header">
          <p class="news-eyebrow">{{ t('آخر الأخبار', 'Recent News') }}</p>
          <h2 id="news-heading" class="news-main-title">{{ t('أخبار أبو طارق', 'Abou Tarek News') }}</h2>
        </div>
        <div class="news-grid">
          <article v-for="article in newsItems" :key="article.id" class="news-card">
            <div class="news-card-thumb">
              <div class="news-card-thumb-inner" :class="`news-card-thumb-inner--${article.id}`">
                <AppIcon :name="article.icon" :size="28" color="currentColor" aria-hidden="true" />
              </div>
            </div>
            <div class="news-card-body">
              <div class="news-card-top">
                <h3 class="news-card-title">{{ t(article.titleAr, article.titleEn) }}</h3>
                <svg
                  class="news-arrow"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  :class="{ rotated: isAR }"
                >
                  <path d="M7 17L17 7M17 7H7M17 7V17" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" />
                </svg>
              </div>
              <p class="news-card-desc">{{ t(article.excerptAr, article.excerptEn) }}</p>
            </div>
          </article>
        </div>
        <div class="news-more">
          <router-link to="/news" class="news-more-btn">
            {{ t('كل الأخبار', 'View All News') }}
          </router-link>
        </div>
      </div>
    </section>

    <section class="vr-section">
      <div class="vr-inner">
        <div class="vr-content">
          <h2 class="vr-title">{{ t('اكتشف تجربة كشري أبو طارق', 'Experience Koshary Abou Tarek') }}</h2>
          <p class="vr-desc">{{ t(
            'زور مطعمنا الأسطوري في قلب وسط القاهرة واكتشف سر الوصفة التي أبهرت ملايين الزوار من أنحاء العالم.',
            'Visit our legendary restaurant in the heart of Downtown Cairo and discover the secret recipe that has amazed millions of visitors from around the world.'
          ) }}</p>
          <a href="https://storage.net-fs.com/hosting/7825364/32/" target="_blank" rel="noopener" class="vr-btn">
            {{ t('تفضل بزيارتنا', 'Visit Us') }}
          </a>
        </div>
      </div>
    </section>

    <section class="stats-section">
      <div class="stats-inner">
        <template v-for="(stat, i) in landingStats" :key="stat.value">
          <div class="stat-item">
            <span class="stat-num">{{ stat.value }}</span>
            <span class="stat-lbl">{{ t(stat.labelAr, stat.labelEn) }}</span>
          </div>
          <div v-if="i < landingStats.length - 1" class="stat-divider" aria-hidden="true"></div>
        </template>
      </div>
    </section>

    <section class="reviews-section">
      <div class="reviews-header">
        <p class="reviews-eyebrow">{{ t('آراء عملائنا', 'Client Testimonials') }}</p>
        <h2 class="reviews-title">{{ t('ماذا يقولون عنّا', 'What They Say About Us') }}</h2>
      </div>
      <div class="reviews-track-wrap">
        <div class="reviews-overlay"></div>
        <div class="reviews-track" :class="`reviews-track--${reviewIndex}`">
          <div v-for="(review, i) in reviews" :key="i" class="review-card">
            <p class="review-text">"{{ t(review.textAr, review.textEn) }}"</p>
            <div class="review-footer">
              <div class="review-stars">
                <span v-for="star in 5" :key="star" class="star" :class="{ filled: star <= review.rating }">★</span>
              </div>
              <div class="review-author">
                <span class="review-name">{{ review.name }}</span>
                <span class="review-role">{{ t(review.roleAr, review.roleEn) }}</span>
              </div>
            </div>
          </div>
        </div>
        <div class="reviews-nav">
          <button class="rev-btn" :disabled="reviewIndex === 0" :aria-label="t('السابق', 'Previous')" @click="prevReview">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M15 18l-6-6 6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
          </button>
          <button class="rev-btn" :disabled="reviewIndex >= maxIndex" :aria-label="t('التالي', 'Next')" @click="nextReview">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none"><path d="M9 18l6-6-6-6" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
          </button>
        </div>
      </div>
    </section>
  </DefaultLayout>
</template>

<script setup>
import { computed, onMounted, ref } from 'vue'
import DefaultLayout from '../layouts/DefaultLayout.vue'
import AppIcon from '../components/AppIcon.vue'
import { useLanguage } from '../composables/useLanguage'
import { usePageMeta } from '../composables/usePageMeta'
import allNewsData from '../data/news.json'
import reviewsData from '../data/reviews.json'
import statsData from '../data/stats.json'
import featuredArticles from '../data/featured.json'

const { t, isAR } = useLanguage()
usePageMeta({ title: 'إمبراطورية أبو طارق', description: 'Koshary Abou Tarek — Egypt\'s legendary koshary since the 1950s' })

const heroVisible = ref(false)
onMounted(() => setTimeout(() => { heroVisible.value = true }, 80))

const newsItems = allNewsData.slice(0, 3)
const reviews = reviewsData
const landingStats = statsData.landing

const reviewIndex = ref(0)
const maxIndex = computed(() => Math.max(0, reviews.length - 2))

function nextReview() { if (reviewIndex.value < maxIndex.value) reviewIndex.value++ }
function prevReview() { if (reviewIndex.value > 0) reviewIndex.value-- }
</script>
