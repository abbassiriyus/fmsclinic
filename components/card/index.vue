<script setup>
const localePath = useLocalePath();
defineProps({
  data: {
    type: Object,
    required: true,
  },
  type: {
    type: String,
    default: "doctor",
  },
});
</script>
<template>
  <div class="card" :class="[`card-${type}`]">
    <div class="card-image">
      <Image :src="data.image" />
    </div>
    <div class="card-info">
      <h3 class="card-info__title">
        {{ data.title }}
      </h3>
      <template v-if="type === 'doctor'">
        <span class="card-info__subtitle">
          {{ data.sub_title }}
        </span>
        <ul class="card-tag">
          <li class="card-tag__item">
            <Icon name="star" />
            <b>
              {{ data.rating }}
            </b>
          </li>
          <li class="card-tag__item">
            <span> {{ $t("patient") }}: </span>
            <b>
              {{ data.count_articles }}
            </b>
          </li>
          <li class="card-tag__item">
            <span> {{ $t("reviews") }}: </span>
            <b>{{ data.count_reviews }}</b>
          </li>
          <li class="card-tag__item">
            <span> {{ $t("doctor.practicesPerformed") }}: </span>
            <b>{{ data.count_receipts }}</b>
          </li>
        </ul>
        <div class="card-info__actions">
          <Btn class="card-info__button" :data-text="$t('booking')" @click.stop="
            $router.push(
              localePath({
                query: { doctor_id: data.id },
              })
            )
            ">
            {{ $t("booking") }}
          </Btn>
          <button class="card-info__button card-info__button--secondary" @click.stop="
            $router.push(
              localePath({
                path: '/doctor/' + data.slug,
              })
            )
            ">
            {{ $t("moreDetails") }}
          </button>
        </div>
      </template>
      <ul class="card-items" v-else>
        <li class="card-items__item">
          <span class="_1">{{ $t("manufacturer") }}:</span>
          <span class="_2">{{ data.short_content }}</span>
        </li>
        <li class="card-items__item">
          <span class="_1">{{ data.sub_title }}</span>
        </li>
      </ul>
    </div>
  </div>
</template>
<style lang="scss" scoped>
@use "@/assets/scss/config/mixins" as *;

.card {
  height: 100%;
  display: flex;
  flex-direction: column;
  cursor: pointer;
  border-radius: 12px;

  &-doctor {
    border: 1px solid #E5E7EB;
    padding: var(--space-20);
    transition: all 0.25s ease;

    &:hover {
      border-color: var(--red-1);
      box-shadow: 0 4px 12px rgba(220, 38, 38, 0.15);
    }
  }

  &-image {
    margin-bottom: var(--space-20);
    display: block;

    .image {
      --ratio: 0.971;
      display: block;

      :deep(img) {
        object-position: top center;
        border-radius: 12px;

      }
    }

  }

  &-info {
    display: flex;
    flex-direction: column;
    flex: 1;

    &__title {
      @include text(24, var(--black-1), 700, 140%);
      margin-bottom: 6px;

      .card-equipment & {
        margin-bottom: 12px;
      }
    }

    &__subtitle {
      @include text(20, rgba(var(--black), 0.6), 400, 150%);
      margin-bottom: var(--space-16);
    }

    &__actions {
      display: flex;
      gap: 12px;
      margin-top: var(--space-20);

    }

    &__button {
      height: var(--size-btn-52);
      border: none;
      outline: none;
      display: flex;
      align-items: center;
      justify-content: space-between;
      transition: all 0.25s ease;
      background-color: var(--red-1);
      border-radius: 12px;
      text-align: center;
      padding: 0 12px !important;
      cursor: pointer;
      @include text(18, var(--white-1), 600, 150%);
      white-space: nowrap;
      gap: 12px !important;
      flex: 0 0 auto;

      &::before {
        padding-right: 36px;
        padding-left: 12px;
        font-size: 18px;
      }



      &:hover {
        background-color: #c72828;
        transform: translateY(-2px);
        box-shadow: 0 4px 12px rgba(220, 38, 38, 0.3);
      }

      &:active {
        transform: translateY(0);
        box-shadow: 0 2px 6px rgba(220, 38, 38, 0.2);
      }

      &--secondary {
        background-color: transparent;
        color: var(--primary-1);
        flex: 0 0 auto;
        text-decoration: underline;
        text-underline-offset: 4px;
        padding: 0 !important;
        @include text(18, var(--primary-1), 500, 150%);
        flex: 1;
        text-align: center;
        justify-content: center;


        &:hover {
          background-color: transparent;
          color: #c72828;
          transform: none;
          box-shadow: none;
          text-decoration: underline;
        }

        &:active {
          transform: none;
          box-shadow: none;
        }
      }
    }
  }

  &-items {
    margin-top: auto;

    .card-equipment & {
      margin-top: 0;
    }

    &__item {
      display: flex;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
      row-gap: 4px;

      &:last-child {
        @include slice(2);
      }

      &:not(:last-child) {
        margin-bottom: 6px;
      }

      span {
        &._1 {
          @include text(18, var(--black-1), 300, 150%);
        }

        &._2 {
          @include text(18, var(--primary-1), 500, 150%);
        }
      }
    }
  }

  &-tag {
    margin-top: auto;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;

    &__item {
      padding: 8px 11px;
      display: flex;
      align-items: center;
      gap: 4px;
      border: 1px solid rgba(var(--red), 0.25);
      background: var(--red-3);
      border-radius: 8px;

      .icon {
        --icon-color: #f79440;
      }

      b {
        @include text(20, var(--red-1), 700, 150%);
      }

      span {
        @include text(20, #26364b, 400, 150%);
      }

    }
  }

  &.doctor-detail {
    flex-direction: row;

    @include devices(xs) {
      flex-wrap: wrap;
    }

    .card {
      &-wrapper {
        align-items: flex-start;
      }

      &-image {
        flex: 0 0 233px;
        max-width: 233px;
        margin-right: var(--space-24);
        margin-bottom: 0px;

        @include devices(xs) {
          flex: 0 0 100%;
          max-width: 100%;
          margin-bottom: var(--space-32);
        }
      }

      &-info {
        &__title {
          @include text(40, #03182b, 700, 130%);
          margin-bottom: 12px;
        }

        &__subtitle {
          @include text(22, #26364b, 400, 150%);
          margin-bottom: var(--space-20);
        }

        &__button {
          padding: 12px var(--space-20);
          background-color: var(--primary-1);
          color: var(--white-1);
          width: max-content;
        }
      }

      &-tag {
        margin-top: 0px;
      }
    }
  }
}
</style>
