<script lang="ts">
import { onMount } from "svelte";
import type { PostForList } from "../utils/content-utils";
import { getCategoryUrl, getPostUrlBySlug, url } from "../utils/url-utils";
export let tags: string[] = [];
export let categories: string[] = [];
export let sortedPosts: PostForList[] = [];

let uncategorized = false;
let query = "";
const formatDate = (date: Date) =>
	new Intl.DateTimeFormat("zh-CN", {
		month: "2-digit",
		day: "2-digit",
		timeZone: "UTC",
	}).format(date);
const getYear = (date: Date) => date.getUTCFullYear();
onMount(() => {
	const params = new URLSearchParams(window.location.search);
	tags = params.getAll("tag");
	categories = params.getAll("category");
	uncategorized = params.get("uncategorized") === "true";
});
$: categoryOptions = [
	...new Set(sortedPosts.map((p) => p.data.category?.trim() || "")),
].sort((a, b) => a.localeCompare(b, "zh-CN"));
$: filteredPosts = sortedPosts.filter((post) => {
	const category = post.data.category?.trim() || "";
	if (categories.length > 0 && !categories.includes(category)) return false;
	if (tags.length > 0 && !post.data.tags.some((tag) => tags.includes(tag)))
		return false;
	if (uncategorized && category) return false;
	const needle = query.trim().toLowerCase();
	if (
		needle &&
		![post.data.title, post.data.description, category, ...post.data.tags]
			.join(" ")
			.toLowerCase()
			.includes(needle)
	)
		return false;
	return true;
});
$: groups = [
	...new Set(filteredPosts.map((post) => getYear(post.data.published))),
]
	.sort((a, b) => b - a)
	.map((year) => ({
		year,
		posts: filteredPosts.filter(
			(post) => getYear(post.data.published) === year,
		),
	}));
</script>

<section class="archive-view">
  <header class="archive-heading">
    <div class="section-kicker">THE ARCHIVE</div>
    <h1>文章归档</h1>
    <p>在持续积累的文章中寻找想看的内容。</p>
  </header>
  <div class="archive-controls">
    <div class="archive-search"><label for="archive-query">在归档中搜索</label><input id="archive-query" type="search" placeholder="输入标题、关键词或标签…" bind:value={query} /></div>
    <nav class="archive-categories" aria-label="按分类筛选">
      <a class:active={!categories.length && !tags.length && !uncategorized} href={url("/archive/")} data-no-swup>全部文章</a>
      {#each categoryOptions as category}
        <a class:active={category ? categories.includes(category) : uncategorized} href={getCategoryUrl(category)} data-no-swup>{category || "未分类"}</a>
      {/each}
    </nav>
  </div>
  <div class="archive-status">
    <span aria-live="polite">{filteredPosts.length} 篇文章{tags.length ? " · 标签：" + tags.join("、") : ""}</span>
    {#if categories.length || tags.length || uncategorized}<a href={url("/archive/")} data-no-swup>清除筛选</a>{/if}
  </div>
  {#if groups.length === 0}<p class="empty-state">暂未找到符合条件的文章。试试其他分类或关键词。</p>{/if}
  {#each groups as group}
    <section class="archive-year">
      <h2>{group.year}<small>{group.posts.length} 篇</small></h2>
      <ol>
        {#each group.posts as post}
          <li><a href={getPostUrlBySlug(post.slug)}><time datetime={post.data.published.toISOString()}>{formatDate(post.data.published)}</time><span><strong>{post.data.title}</strong><small>{post.data.category || "随笔"}</small></span><span class="archive-arrow" aria-hidden="true">↗</span></a></li>
        {/each}
      </ol>
    </section>
  {/each}
</section>
