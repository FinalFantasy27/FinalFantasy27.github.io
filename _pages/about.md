---
layout: about
title: about
permalink: /
subtitle: PhD Student in Philosophy, University of St Andrews

profile:
  align: right
  image: profile.jpg
  image_circular: false # crops the image to make it circular

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<aside class="games-sidebar" aria-label="Games">
  <details open>
    <summary>Games</summary>
    <label class="games-search-label" for="games-search">Search games</label>
    <input id="games-search" type="search" placeholder="Search games" oninput="filterGames(this.value)">
    <ul>
      <li data-game-entry><a href="/infrastructure-comparison.html">大国的基础设施如何比较</a></li>
      <li data-game-entry><a href="/reversal-v0.9.html">逆转奏章 · 渡江疑报</a></li>
      <li data-game-entry>
        <a href="/ame-water-garden-v3.html">水龙头与波纹</a>
        <a class="game-post-link" href="/blog/2026/water-garden/">Post</a>
      </li>
      <li data-game-entry>
        <a href="/hentai-sheet.html">これって変態？判定シート</a>
        <a class="game-post-link" href="/blog/2026/korette-hentai-hantei-sheet/">Post</a>
      </li>
      <li data-game-entry>
        <a href="/quine-bond-notation.html">Quine bond notation</a>
        <a class="game-post-link" href="/blog/2026/quine-bond-notation/">Post</a>
      </li>
    </ul>
    <p class="games-no-results" hidden>No matching games.</p>
  </details>
</aside>

<style>
  .games-sidebar {
    padding: 0.85rem 1rem;
    border: 1px solid var(--global-divider-color);
    border-radius: 0.5rem;
    background: var(--global-bg-color);
    box-shadow: 0 2px 9px rgb(0 0 0 / 8%);
    font-size: 0.92rem;
  }

  .games-sidebar summary {
    cursor: pointer;
    font-size: 1.12rem;
    font-weight: 600;
  }

  .games-sidebar input {
    width: 100%;
    margin-top: 0.45rem;
  }

  .games-search-label {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
  }

  .games-sidebar ul {
    margin: 0.65rem 0 0;
    padding-left: 1.1rem;
  }

  .games-sidebar li {
    margin: 0.4rem 0;
  }

  .games-post-link {
    display: inline-block;
    margin-left: 0.45rem;
    font-size: 0.82rem;
  }

  @media (min-width: 1750px) {
    .games-sidebar {
      position: fixed;
      top: 6.5rem;
      left: max(1rem, calc(50% - 870px));
      width: 235px;
      z-index: 5;
    }
  }

  @media (max-width: 1749px) {
    .games-sidebar {
      margin: 0 0 1.5rem;
    }
  }
</style>

<script>
  function filterGames(query) {
    const normalized = query.trim().toLocaleLowerCase();
    const entries = [...document.querySelectorAll("[data-game-entry]")];
    let visible = 0;

    entries.forEach((entry) => {
      const matches = entry.textContent.toLocaleLowerCase().includes(normalized);
      entry.hidden = !matches;
      if (matches) visible += 1;
    });

    document.querySelector(".games-no-results").hidden = visible > 0;
  }
</script>

I am a PhD student in Philosophy at the University of St Andrews. Before beginning my PhD at the University of St Andrews, I completed an MA in Logic and Philosophy of Science at the Munich Center for Mathematical Philosophy, Ludwig-Maximilians-Universität München.

My primary philosophical interests are logic (especially mathematical and philosophical logic), formal epistemology, and metaphysics. I also have general interests in philosophy of science. My current work focuses on modal logic, especially bundled fragments of modal logic, e.g., noncontingency logic, together with their algebra, representation, and model theory, as well as on the philosophical applications of formal methods.

I am also mainly interested in VTubers (especially Nijisanji), cinema (especially film history), anime and manga, literature, and Japanese comedy (manzai and conte). I warmly welcome conversations on these topics.

我的兴趣包括数理逻辑和哲学逻辑、虚拟主播（尤其是[彩虹社](/gallery/#nijisanji-favorites)）、哲学、电影（尤其是电影史，[我的豆瓣](https://www.douban.com/people/150548369/)）、动漫与漫画、文学，以及日本喜剧（漫才、短剧等）。交流大欢迎 🥹

<p class="site-badge">
  <a href="https://destroy.spritefusion.com/?from=badge&amp;url=https%3A%2F%2Ffinalfantasy27.github.io%2F" target="_blank" rel="noopener noreferrer">
    <img src="https://destroy.spritefusion.com/badge-light.svg" alt="Destroy this website" width="180" height="40" loading="lazy">
  </a>
</p>

> _Doing justice to what we know._
> — Hao Wang

For publications, see the [publications page](/publications/). A complete curriculum vitae is available [as a PDF](/assets/pdf/CV.pdf).
