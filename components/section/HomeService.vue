<script setup>
const localePath = useLocalePath();
const { list } = useService();
const gutter = { xxl: 24, xl: 20, sm: 16, xs: 12 };
</script>

<template>
  <section class="service section container">
    <div class="service-inner">
      <div class="service-inner__container container">
        <ARow :gutter="[gutter, gutter]" align="stretch">
          <ACol :lg="8" :xs="24">
            <div class="service-intro" data-aos="fade-right" data-aos-duration="300" data-aos-offset="300">
              <div class="service-intro__badge">
                {{ $t("service.badge") }}
              </div>
              <h2 class="service-intro__title">{{ $t("service.title2") }}</h2>
              <p class="service-intro__description">
                {{ $t("service.description") }}
              </p>
              <NuxtLink :to="localePath('/service')">
                <Btn variant="primary" :data-text="$t('viewAll')">
                  {{ $t("viewAll") }}
                </Btn>
              </NuxtLink>
            </div>
          </ACol>
          <ACol :lg="2" :xs="0"></ACol>
          <ACol :lg="14" :xs="0">
            <ARow :gutter="[gutter, gutter]">
              <ACol v-for="(service, index) in list.slice(0, 6)" :lg="12" :xs="24">
                <CardService data-aos="fade-up" data-aos-duration="300" data-aos-offset="300"
                  :data-aos-delay="(index + 1) * 150" :data="service" :index="index" />
              </ACol>
            </ARow>
          </ACol>
          <ACol span="24">
            <div class="service-carousel">
              <Swiper :modules="[SwiperAutoplay]" :slides-per-view="'auto'" :space-between="16" :autoplay="{
                delay: 2500,
                disableOnInteraction: false,
              }" :loop="true">
                <SwiperSlide v-for="(service, index) in list" :key="service.id">
                  <CardService :data="service" :index="index" />
                </SwiperSlide>
              </Swiper>
            </div>
          </ACol>
        </ARow>
      </div>
    </div>
  </section>
</template>

<style lang="scss" scoped>
@use "@/assets/scss/config/mixins" as *;

.service {


  &-inner {
    position: relative;
    background-color: #f9f9ff;
    background-repeat: no-repeat;
    background-position: left bottom;
    margin-left: var(--space-40);
    margin-right: var(--space-40);
    padding: var(--space-32);
    border-radius: 20px;
    margin-top: -220px;
    z-index: 1;
    background-image: url("@/assets/images/service-pattern.png");

    @include devices(xxl) {
      margin-top: -200px;
    }

    @include devices(xl) {
      margin-top: -180px;
    }

    @include devices(lg) {
      margin-top: -160px;
    }

    @include devices(md) {
      margin-top: -140px;
    }

    @include devices(sm) {
      margin-top: -120px;
    }

    @include devices(xs) {
      margin-top: -100px;
      margin-right: 0;
      margin-left: 0;
    }

    &__container {
      max-width: var(--width-mini-container);
      padding: 0 !important;
    }
  }

  &-intro {
    display: flex;
    flex-direction: column;
    position: sticky;
    top: 16px;
    padding-right: var(--space-40);

    @include devices(sm) {
      padding-right: 0;
      margin-bottom: var(--space-32);
    }

    &__badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: linear-gradient(135deg, rgba(220, 38, 38, 0.08), rgba(185, 28, 28, 0.12));
      color: #DC2626;
      padding: 10px 20px;
      border-radius: 50px;
      font-size: 14px;
      font-weight: 600;
      width: fit-content;
      margin-bottom: var(--space-24);
      border: 1px solid rgba(220, 38, 38, 0.2);
      letter-spacing: 0.02em;
    }

    &__title {
      @include text(48, var(--black-1), 700, 120%);
      margin-bottom: var(--space-24);

      @include devices(sm) {
        font-size: 36px;
      }
    }

    &__description {
      @include text(18, var(--black-1), 400, 160%);
      margin-bottom: var(--space-32);
      opacity: 0.8;
    }
  }

  &-carousel {
    display: none;

    @include devices(md) {
      display: block;
      margin-top: 16px;
    }

    :deep(.swiper-slide) {
      width: 320px;

      @include devices(sm) {
        width: 280px;
      }
    }
  }
}
</style>
