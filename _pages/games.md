---
layout: page
title: '<img src="/assets/img/quine-bond-icon.svg" alt="Games" title="Games" width="30" height="24" style="vertical-align: middle;">'
permalink: /games/
nav: true
nav_order: 8
---

<h1 class="games-page-title">Games</h1>
<p class="games-page-intro">Interactive games and projects.</p>

<div class="games-list">
  <article class="game-entry">
    <h2><a href="/infrastructure-comparison.html">大国的基础设施如何比较：复杂国土基础设施规模化兑现指数研究与排名</a></h2>
    <p class="game-meta">上线日期：2026年12月31日</p>
  </article>

  <article class="game-entry">
    <h2><a href="/reversal-v0.9.html">逆转奏章 · 渡江疑报</a></h2>
    <p class="game-meta">上线日期：2026年12月24日</p>
  </article>

  <article class="game-entry">
    <h2>
      <a href="/ame-water-garden-v3.html">水龙头与波纹</a>
      <span class="game-post-link">· <a href="/blog/2026/water-garden/">Blog Post</a></span>
    </h2>
    <p class="game-meta">上线日期：2026年12月16日</p>
    <div class="game-description">
      调整水龙头来创造属于自己的波纹和水花，<br>
      消耗时光和解压吧，<br>
      就像盯着柏油路看一样——*
      <p>* 莉泽（リゼ・ヘルエスタ）喜欢盯着沥青路面看</p>
    </div>
  </article>

  <article class="game-entry">
    <h2>
      <a class="hentai-title" href="/hentai-sheet.html">これって変態？判定シート</a>
      <span class="game-post-link">· <a href="/blog/2026/korette-hentai-hantei-sheet/">Blog Post</a></span>
    </h2>
    <p class="game-meta">上线日期：2026年12月2日</p>
    <p>健屋花那、猫又おかゆ、椎名唯華に着想を得た、全40問の三択式チェックシート。</p>
  </article>

  <article class="game-entry">
    <h2>
      <a href="/quine-bond-notation.html">Quine bond notation</a>
      <span class="game-post-link">· <a href="/blog/2026/quine-bond-notation/">Blog Post</a></span>
    </h2>
    <p class="game-meta">上线日期：2026年10月30日</p>
    <p>用蒯因连线记法制作表情包或颜文字吧！</p>
    <img src="{{ '/assets/img/blog/quine-kaomoji-examples.png' | relative_url }}" alt="两种使用蒯因连线记法制作的表情和颜文字" class="game-example-image">
  </article>
</div>

<style>
  .games-page-title {
    margin-bottom: 0.2rem;
  }

  .games-page-intro {
    margin: 0 0 1.5rem;
    font-size: 1.2rem;
    font-weight: 500;
  }

  .games-list {
    display: grid;
    gap: 1.25rem;
  }

  .game-entry {
    padding: 1rem 1.2rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    background: var(--global-bg-color);
    box-shadow: 0 2px 9px rgb(0 0 0 / 6%);
  }

  .game-entry h2 {
    margin: 0 0 0.35rem;
    font-size: 1.2rem;
  }

  .games-list a {
    color: #2457c5 !important;
    text-decoration: underline #2457c5 !important;
    text-underline-offset: 0.15em;
  }

  .games-list .hentai-title {
    color: #ff2ba6 !important;
    text-decoration-color: #ff2ba6 !important;
  }

  .game-post-link {
    font-size: 0.9em;
    font-weight: 400;
    white-space: nowrap;
  }

  .game-meta {
    margin: 0 0 0.75rem;
    color: var(--global-text-color-light);
    font-size: 0.9rem;
  }

  .game-description {
    padding: 0.9rem 1rem;
    border-left: 3px solid var(--global-theme-color);
    background: rgb(127 127 127 / 7%);
    line-height: 1.8;
  }

  .game-description p {
    margin: 0.8rem 0 0;
    font-size: 0.9rem;
  }

  .game-example-image {
    display: block;
    width: min(100%, 220px);
    height: auto;
    margin-top: 1rem;
  }
</style>
