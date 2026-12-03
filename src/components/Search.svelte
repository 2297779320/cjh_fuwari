<script lang="ts">
import I18nKey from "@i18n/i18nKey";
import { i18n } from "@i18n/translation";
import Icon from "@iconify/svelte";
import { url } from "@utils/url-utils.ts";
import { onMount } from "svelte";
import type { SearchResult } from "@/global";

let keywordDesktop = "";
let keywordMobile = "";
let result: SearchResult[] = [];
let isSearching = false;
let pagefindLoaded = false;
let initialized = false;
let searched = false;

let desktopInput: HTMLInputElement | undefined;
let mobileInput: HTMLInputElement | undefined;

const PAGE_SIZE = 20;

const fakeResult: SearchResult[] = [
	{
		url: url("/"),
		meta: { title: "This Is a Fake Search Result" },
		excerpt:
			"Because the search cannot work in the <mark>dev</mark> environment.",
	},
	{
		url: url("/"),
		meta: { title: "If You Want to Test the Search" },
		excerpt: "Try running <mark>npm build && npm preview</mark> instead.",
	},
];

const togglePanel = () => {
	const panel = document.getElementById("search-panel");
	panel?.classList.toggle("float-panel-closed");
};

const setPanelVisibility = (show: boolean, isDesktop: boolean): void => {
	const panel = document.getElementById("search-panel");
	if (!panel || !isDesktop) return;

	if (show) {
		panel.classList.remove("float-panel-closed");
	} else {
		panel.classList.add("float-panel-closed");
	}
};

const search = async (keyword: string, isDesktop: boolean): Promise<void> => {
	if (!keyword) {
		setPanelVisibility(false, isDesktop);
		result = [];
		searched = false;
		return;
	}

	if (!initialized) {
		return;
	}

	isSearching = true;

	try {
		let searchResults: SearchResult[] = [];

		if (import.meta.env.PROD && pagefindLoaded && window.pagefind) {
			const response = await window.pagefind.search(keyword);
			searchResults = await Promise.all(
				response.results.map((item) => item.data()),
			);
		} else if (import.meta.env.DEV) {
			searchResults = fakeResult;
		} else {
			searchResults = [];
			console.error("Pagefind is not available in production environment.");
		}

		result = searchResults;
		searched = true;
		// 有关键词就保持面板可见：零结果时显示提示，而不是静默消失
		setPanelVisibility(true, isDesktop);
	} catch (error) {
		console.error("Search error:", error);
		result = [];
		searched = true;
		setPanelVisibility(true, isDesktop);
	} finally {
		isSearching = false;
	}
};

// 防抖：输入过程中不逐字查询，桌面与移动各用一个计时器
let timerDesktop: ReturnType<typeof setTimeout> | undefined;
let timerMobile: ReturnType<typeof setTimeout> | undefined;

const scheduleSearch = (keyword: string, isDesktop: boolean) => {
	const timer = isDesktop ? timerDesktop : timerMobile;
	if (timer) clearTimeout(timer);
	const next = setTimeout(() => {
		void search(keyword, isDesktop);
	}, 200);
	if (isDesktop) timerDesktop = next;
	else timerMobile = next;
};

onMount(() => {
	const initializeSearch = () => {
		initialized = true;
		pagefindLoaded =
			typeof window !== "undefined" &&
			!!window.pagefind &&
			typeof window.pagefind.search === "function";
		// 提高单次返回条数（Pagefind 默认 5 条）
		try {
			window.pagefind?.options?.({ pageSize: PAGE_SIZE });
		} catch {
			/* 旧版本不支持时忽略 */
		}
		if (keywordDesktop) search(keywordDesktop, true);
		if (keywordMobile) search(keywordMobile, false);
	};

	if (import.meta.env.DEV) {
		initializeSearch();
	} else {
		document.addEventListener("pagefindready", initializeSearch);
		document.addEventListener("pagefindloaderror", initializeSearch);
		setTimeout(() => {
			if (!initialized) initializeSearch();
		}, 2000);
	}

	const onKeydown = (e: KeyboardEvent) => {
		if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k") {
			e.preventDefault();
			const input = window.innerWidth >= 1024 ? desktopInput : mobileInput;
			if (window.innerWidth < 1024) {
				document
					.getElementById("search-panel")
					?.classList.remove("float-panel-closed");
			}
			input?.focus();
		}
		if (e.key === "Escape") {
			document
				.getElementById("search-panel")
				?.classList.add("float-panel-closed");
			desktopInput?.blur();
			mobileInput?.blur();
		}
	};
	document.addEventListener("keydown", onKeydown);

	return () => {
		document.removeEventListener("keydown", onKeydown);
		document.removeEventListener("pagefindready", initializeSearch);
		document.removeEventListener("pagefindloaderror", initializeSearch);
	};
});

$: if (initialized) {
	scheduleSearch(keywordDesktop, true);
}

$: if (initialized) {
	scheduleSearch(keywordMobile, false);
}
</script>

<!-- search bar for desktop view -->
<div id="search-bar" class="hidden lg:flex transition-all items-center h-11 mr-2 rounded-lg
      bg-black/[0.04] hover:bg-black/[0.06] focus-within:bg-black/[0.06]
      dark:bg-white/5 dark:hover:bg-white/10 dark:focus-within:bg-white/10
">
    <Icon icon="material-symbols:search" class="absolute text-[1.25rem] pointer-events-none ml-3 transition my-auto text-black/30 dark:text-white/30"></Icon>
    <input placeholder="{i18n(I18nKey.search)}" bind:this={desktopInput} bind:value={keywordDesktop}
           class="transition-all pl-10 pr-12 text-sm bg-transparent outline-0
         h-full w-40 active:w-60 focus:w-60 text-black/50 dark:text-white/50"
    >
    <kbd class="hidden lg:block absolute right-2 text-[0.65rem] text-black/30 dark:text-white/30 border border-black/10 dark:border-white/15 rounded px-1 py-0.5">Ctrl K</kbd>
</div>

<!-- toggle btn for phone/tablet view -->
<button on:click={togglePanel} aria-label="Search Panel" id="search-switch"
        class="btn-plain scale-animation lg:!hidden rounded-lg w-11 h-11 active:scale-90">
    <Icon icon="material-symbols:search" class="text-[1.25rem]"></Icon>
</button>

<!-- search panel -->
<div id="search-panel" class="float-panel float-panel-closed search-panel absolute md:w-[30rem]
top-20 left-4 md:left-[unset] right-4 shadow-2xl rounded-2xl p-2">

    <!-- search bar inside panel for phone/tablet -->
    <div id="search-bar-inside" class="flex relative lg:hidden transition-all items-center h-11 rounded-xl
      bg-black/[0.04] hover:bg-black/[0.06] focus-within:bg-black/[0.06]
      dark:bg-white/5 dark:hover:bg-white/10 dark:focus-within:bg-white/10
  ">
        <Icon icon="material-symbols:search" class="absolute text-[1.25rem] pointer-events-none ml-3 transition my-auto text-black/30 dark:text-white/30"></Icon>
        <input placeholder="Search" bind:this={mobileInput} bind:value={keywordMobile}
               class="pl-10 absolute inset-0 text-sm bg-transparent outline-0
               focus:w-60 text-black/50 dark:text-white/50"
        >
    </div>

    <!-- search results -->
    {#each result as item}
        <a href={item.url}
           class="transition first-of-type:mt-2 lg:first-of-type:mt-0 group block
       rounded-xl text-lg px-3 py-2 hover:bg-[var(--btn-plain-bg-hover)] active:bg-[var(--btn-plain-bg-active)]">
            <div class="transition text-90 inline-flex font-bold group-hover:text-[var(--primary)]">
                {item.meta.title}<Icon icon="fa6-solid:chevron-right" class="transition text-[0.75rem] translate-x-1 my-auto text-[var(--primary)]"></Icon>
            </div>
            <div class="transition text-sm text-50">
                {@html item.excerpt}
            </div>
        </a>
    {/each}

    {#if searched && result.length === 0}
        <div class="px-3 py-6 text-center text-sm text-50">
            没有找到相关内容，换个关键词试试
        </div>
    {/if}

    {#if result.length >= PAGE_SIZE}
        <div class="px-3 py-2 text-center text-xs text-50">
            仅显示前 {PAGE_SIZE} 条，可用更精确的关键词缩小范围
        </div>
    {/if}
</div>

<style>
  input:focus {
    outline: 0;
  }
  .search-panel {
    max-height: calc(100vh - 100px);
    overflow-y: auto;
  }
</style>
