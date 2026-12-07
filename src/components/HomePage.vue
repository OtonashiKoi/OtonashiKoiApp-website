<script setup>
import portrait from "../assets/brand/otonashi-main.png";
import battle from "../assets/first-snow/home-battle.webp";
import lineup from "../assets/first-snow/home-formation.webp";
import equipment from "../assets/first-snow/home-equipment.webp";
import season from "../assets/first-snow/little-otonashi.webp";
const props = defineProps({ gameUrl: String, discordUrl: String });
const emit = defineEmits(["zoom"]);
const features = [
  {
    image: battle,
    alt: "古城共鬥戰鬥畫面，古城弓手血量、夥伴與戰鬥操作",
    label: "CO-OP ADVENTURE",
    title: "平常一起刷，各自收穫。",
    text: "在同一張地圖共鬥，共享光環與怪物血量。道具每個人各自骰，經驗與金幣依參戰人數分配。",
    link: "#combat",
    more: "了解一般地圖",
  },
  {
    image: equipment,
    alt: "角色資料頁，顯示元素師的裝備欄與戰鬥能力",
    label: "BUILD YOUR CHARACTER",
    title: "從一件裝備，養出你的職業。",
    text: "升級配點、穿裝、強化與鑲嵌，再挑戰轉職。收集怪物卡與寵物，搭配自己的戰鬥方式。",
    link: "#equipment",
    more: "了解裝備養成",
  },
  {
    image: lineup,
    alt: "夥伴編隊頁，艾妲出戰並站在前排",
    label: "COMPANIONS",
    title: "帶艾妲守前排，一起打王。",
    text: "到新手村邀請艾妲，在編隊把她放到前排。一起打怪升級後，替她配點、換裝和選技能。",
    link: "#companions",
    more: "了解夥伴培養與站位",
  },
];
</script>
<template>
  <div class="home-page">
    <section id="home" class="home-hero" aria-labelledby="home-title">
      <div class="home-hero-copy">
        <p class="eyebrow">OTONASHI KOI · WEB RPG</p>
        <h1 id="home-title">音無<span>樂園</span></h1>
        <p class="home-tagline">直播相遇，遊戲裡一起冒險。</p>
        <p class="home-description">
          由 VTuber 音無恋打造的網頁 RPG。<br />用 Discord
          帳號登入，從第一場戰鬥開始，<br
            class="desktop-break"
          />把裝備、職業與隊友，慢慢變成你的冒險日常。
        </p>
        <div class="home-actions">
          <a
            class="button primary"
            :href="props.gameUrl"
            target="_blank"
            rel="noopener noreferrer"
            >進入遊戲 ↗</a
          ><a class="button subtle" href="#game-intro">認識這個遊戲 ↓</a>
        </div>
        <a class="home-creator-link" href="#creator">認識 VTuber 音無恋 →</a>
      </div>
      <div class="home-portrait is-illustration">
        <img
          :src="season"
          alt="小音無披著紅斗篷，在飄雪的木欄前捧起一顆發光的星星"
          width="900"
          height="1440"
          fetchpriority="high"
        /><span aria-hidden="true"
          >星願初雪<br /><small>FIRST SNOW</small></span
        >
      </div>
    </section>
    <section
      id="game-intro"
      class="home-game-intro"
      aria-labelledby="game-intro-title"
    >
      <div class="home-section-heading">
        <p class="eyebrow">THE GAME</p>
        <h2 id="game-intro-title">這裡，是你的冒險日常。</h2>
        <p>打怪、收集、養成，也可以找隊友一起挑戰。</p>
      </div>
      <article
        v-for="(feature, i) in features"
        :key="feature.label"
        class="home-feature"
        :class="{ 'reverse-feature': i % 2 }"
      >
        <button
          class="home-game-picture"
          @click="emit('zoom', { image: feature.image, title: feature.title })"
          :aria-label="`放大${feature.title}遊戲畫面`"
        >
          <img
            :src="feature.image"
            :alt="feature.alt"
            width="780"
            height="1688"
            loading="lazy"
          /><span aria-hidden="true">＋</span>
        </button>
        <div class="home-feature-copy">
          <p class="eyebrow">{{ feature.label }}</p>
          <h3>{{ feature.title }}</h3>
          <p>{{ feature.text }}</p>
          <a class="home-text-link" :href="feature.link"
            >{{ feature.more }} ↗</a
          >
        </div>
      </article>
      <p class="home-image-note">
        遊戲畫面使用示範角色與資料；實際內容以遊戲內為準。
      </p>
    </section>
    <section id="creator" class="home-creator" aria-labelledby="creator-title">
      <div class="creator-portrait">
        <img
          :src="portrait"
          alt="音無恋角色半身立繪"
          width="859"
          height="2304"
          loading="lazy"
        />
      </div>
      <div class="creator-copy">
        <p class="eyebrow">MEET THE CREATOR</p>
        <h2 id="creator-title">音無恋<small>Otonashi Koi</small></h2>
        <p class="creator-role">台灣 VTuber · 遊戲設計師</p>
        <p>
          我是音無恋，也是音無樂園的創作者。<br />直播裡一起玩遊戲、聊日常，也把想玩的冒險，慢慢做成這座樂園。
        </p>
        <p>
          喜歡日麻、將棋，或只是想來坐坐聊天，都歡迎。直播外，也可以在遊戲和
          Discord 社群繼續相遇。
        </p>
        <div class="creator-topics">
          <span>遊戲</span><span>日麻・將棋</span><span>雜談</span
          ><span>遊戲製作</span>
        </div>
        <div class="creator-links">
          <a
            href="https://www.youtube.com/@%E9%9F%B3%E7%84%A1%E6%81%8B"
            target="_blank"
            rel="noopener noreferrer"
            >YouTube ↗</a
          ><a
            href="https://www.twitch.tv/otonashikoi"
            target="_blank"
            rel="noopener noreferrer"
            >Twitch ↗</a
          ><a :href="props.discordUrl" target="_blank" rel="noopener noreferrer"
            >Discord 社群 ↗</a
          >
        </div>
      </div>
    </section>
    <section class="home-next">
      <a href="#guide"
        ><span class="eyebrow">HOW TO PLAY</span>
        <h3>基礎教學</h3>
        <p>從第一把木劍到夥伴、寵物與世界王。</p>
        <span class="home-next-arrow" aria-hidden="true">↗</span></a
      ><a href="#updates"
        ><img
          :src="season"
          alt="星願初雪的小音無"
          width="900"
          height="1440"
          loading="lazy"
        />
        <div>
          <span class="eyebrow">SEASON UPDATE</span>
          <h3>本季指南 · 星願初雪</h3>
          <p>12 月 5 日 18:00（台灣時間）起開放登入。查看委託、抽券與換季繼承規則。</p>
        </div>
        <span class="home-next-arrow" aria-hidden="true">↗</span></a
      >
    </section>
  </div>
</template>
