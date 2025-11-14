<script setup lang="ts">
import { ref } from "vue";
import Header from "./components/Header.vue";
import PreviewBlock from "./components/PreviewBlock.vue";
import type { Client, User } from "./shared/types";

const test = ref<User>()
const test2 = ref<Client>()
</script>

<template>
  <Header />

  <PreviewBlock />

  <container>
    <div class="margin latest-ep">
      <p class="main-text">Latest episodes</p>
      <ul class="button-list">
        <li><button class="button1">View all episodes</button></li>
        <li><button class="button2">Gear</button></li>
        <li><button class="button2 button3">Tips & Tricks</button></li>
      </ul>
    </div>
    <ul>
      <li>
        <div class="card1">
          <div class="padding">
            <img height="432px" class="ep1-img" src="./source/episode-3.jpg" />
            <div class="block-content">
              <a class="ep-link" href="#">Gear</a>
              <p class="blue">Episode 3</p>
              <h1 class="main-text margin_card">
                Should you get<br />
                outboard audio gear?
              </h1>
              <p class="text-normal">
                Is hardware really worth it when it comes to podcasting? The
                answer is...it <br />depends. Here’s our reasons on why you
                might want to consider picking <br />something up.
              </p>
              <button class="button4">View Episode Details</button>
            </div>
          </div>
        </div>
      </li>
      <li>
        <div class="card1">
          <div class="padding">
            <img class="ep1-img" src="./source/episode-2.jpg" />
            <div class="block-content">
              <a class="ep-link" href="#">Tips & Tricks</a>
              <p class="blue">Episode 2</p>
              <h1 class="main-text margin_card">
                Mic tricks to take you to the next level
              </h1>
              <p class="text-normal">
                Stop rolling with those default settings on your mic. These
                small tweaks will take you from sounding good to great.
              </p>
              <button class="button4">View Episode Details</button>
            </div>
          </div>
        </div>
      </li>
      <li>
        <div class="card1">
          <div class="padding">
            <img height="432px" class="ep1-img" src="./source/episode-1.jpg" />
            <div class="block-content">
              <a class="ep-link" href="#">Gear</a>
              <p class="blue">Episode 1</p>
              <h1 class="main-text margin_card">
                The best microphone under $200
              </h1>
              <p class="text-normal">
                Is hardware really worth it when it comes to podcasting? The
                answer is...it <br />depends. Here’s our reasons on why you
                might want to consider picking <br />something up.
              </p>
              <button class="button4">View Episode Details</button>
            </div>
          </div>
        </div>
      </li>
    </ul>
  </container>
  <!-- <div class="swiper mySwiper">
    <div class="swiper-wrapper">
      <div class="swiper-slide">
        <img class="swiper-img" src="./source/gallery-1.jpg" />
      </div>
      <div class="swiper-slide">
        <img class="swiper-img" src="./source/gallery-1.jpg" />
      </div>
      <div class="swiper-slide">
        <img class="swiper-img" src="./source/gallery-1.jpg" />
      </div>
      <div class="swiper-slide">
        <img class="swiper-img" src="./source/gallery-1.jpg" />
      </div>
    </div>
    <div class="swiper-pagination"></div>

    <div class="swiper-button-next"><button class="next"></button></div>
    <div class="swiper-button-prev"><button class="prev"></button></div>

    <div class="swiper-scrollbar"></div>
  </div> -->

  <div class="main-menu">
    <div class="logo">Castaway</div>
    <ul class="listen-list">
      <li>
        <a href="#" class="spotify"></a>
      </li>
      <li>
        <a href="#" class="link1"></a>
      </li>
      <li>
        <a href="#" class="link2"></a>
      </li>
      <li>
        <a href="#" class="link3"></a>
      </li>
      <li>
        <a href="#" class="link4"></a>
      </li>
    </ul>
  </div>
</template>

<style scoped lang="scss"></style>
