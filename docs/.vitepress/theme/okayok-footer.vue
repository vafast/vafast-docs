<script setup lang="ts">
/**
 * Okayok 产品栏按受众分组，只出文字链接。
 * 数据源：okayok-api okayok_products。构建时快照兜底，浏览器再拉一次（缓存 5 分钟）。
 */
import { computed, onMounted, ref } from 'vue'
import { useData } from 'vitepress'
import { useLayout } from 'vitepress/theme-without-fonts'

import snapshot from './okayok-family.json'

interface Product {
    slug: string
    name: string
    name_zh: string | null
    url: string
    show_in_footer: boolean
    group: string | null
}

interface FooterColumn {
    title: string
    links: { label: string; href: string }[]
}

/** 与 okayok-shared 的栏目顺序一致。 */
const productGroups = [
    { key: 'photographer', title: 'Photographers', titleZh: '摄影师' },
    { key: 'designer', title: 'Designers', titleZh: '设计师' },
    { key: 'developer', title: 'Developers', titleZh: '开发者' },
    { key: 'writer', title: 'Writers', titleZh: '文字工作者' },
    { key: 'imaging', title: 'Imaging', titleZh: '影像' },
    { key: 'general', title: 'General', titleZh: '通用' },
    { key: 'other', title: 'Other', titleZh: '其他' }
]

const FAMILY_URL = 'https://api.okayok.ai/api/public/okayok-family'
const CACHE_KEY = 'okayok-family:v2'
const CACHE_TTL_MS = 5 * 60 * 1000

function readString(record: object, key: string): string | null {
    const value = Reflect.get(record, key)
    return typeof value === 'string' ? value : null
}

function readProducts(value: unknown): Product[] {
    if (!value || typeof value !== 'object') return []
    const rows = Reflect.get(value, 'products')
    if (!Array.isArray(rows)) return []
    const products: Product[] = []
    for (const item of rows) {
        if (!item || typeof item !== 'object') continue
        const slug = readString(item, 'slug')
        const name = readString(item, 'name')
        const url = readString(item, 'url')
        if (!slug || !name || !url) continue
        products.push({
            slug,
            name,
            name_zh: readString(item, 'name_zh'),
            url,
            show_in_footer: Reflect.get(item, 'show_in_footer') !== false,
            group: readString(item, 'group')
        })
    }
    return products
}

/** 线上列表还没有 group 时，用快照里的受众。 */
function withSnapshotGroups(rows: Product[]): Product[] {
    const groups = new Map(readProducts(snapshot).map((product) => [product.slug, product.group]))
    return rows.map((product) => ({
        ...product,
        group: product.group ?? groups.get(product.slug) ?? null
    }))
}

const { lang } = useData()
const { hasSidebar } = useLayout()
const products = ref<Product[]>(readProducts(snapshot))

const isZh = computed(() => lang.value.startsWith('zh'))
const columns = computed((): FooterColumn[] => {
    const visible = products.value.filter((product) => product.show_in_footer && product.slug !== 'okayok')
    const grouped = productGroups.flatMap((group) => {
        const links = visible
            .filter((product) => product.group === group.key)
            .map((product) => ({
                label: isZh.value && product.name_zh ? product.name_zh : product.name,
                href: product.url
            }))
        if (links.length === 0) return []
        return [{ title: isZh.value ? group.titleZh : group.title, links }]
    })
    if (grouped.length > 0) return grouped
    const links = visible.map((product) => ({
        label: isZh.value && product.name_zh ? product.name_zh : product.name,
        href: product.url
    }))
    if (links.length === 0) return []
    return [{ title: isZh.value ? '产品' : 'Products', links }]
})

onMounted(async () => {
    try {
        const raw = localStorage.getItem(CACHE_KEY)
        if (raw) {
            const parsed: unknown = JSON.parse(raw)
            if (parsed && typeof parsed === 'object') {
                const at = Reflect.get(parsed, 'at')
                const rows = withSnapshotGroups(readProducts(Reflect.get(parsed, 'data')))
                if (typeof at === 'number' && Date.now() - at < CACHE_TTL_MS && rows.length) {
                    products.value = rows
                    return
                }
            }
        }
    } catch {}
    try {
        const ctrl = new AbortController()
        const timer = setTimeout(() => ctrl.abort(), 5000)
        const res = await fetch(FAMILY_URL, { signal: ctrl.signal })
        clearTimeout(timer)
        if (!res.ok) return
        const rows = withSnapshotGroups(readProducts(await res.json()))
        if (rows.length) products.value = rows
    } catch {
        /* keep snapshot */
    }
})
</script>

<template>
    <footer class="okayok-footer" :class="{ 'has-sidebar': hasSidebar }">
        <div class="okayok-footer-inner">
            <div v-for="col in columns" :key="col.title" class="okayok-footer-col">
                <p class="okayok-footer-title">{{ col.title }}</p>
                <ul>
                    <li v-for="l in col.links" :key="col.title + l.href">
                        <a :href="l.href" target="_blank" rel="noopener noreferrer">{{ l.label }}</a>
                    </li>
                </ul>
            </div>
        </div>
    </footer>
</template>

<style scoped>
.okayok-footer {
    border-top: 1px solid var(--vp-c-divider);
    padding: 32px 24px;
    background: var(--vp-c-bg);
    position: relative;
    z-index: 1;
}
@media (min-width: 960px) {
    .okayok-footer.has-sidebar {
        padding-left: calc(var(--vp-sidebar-width) + 32px);
    }
}
.okayok-footer-inner {
    max-width: 1152px;
    margin: 0 auto;
    display: flex;
    flex-wrap: wrap;
    gap: 28px 40px;
}
.okayok-footer-col {
    min-width: 140px;
}
.okayok-footer-col ul {
    display: block;
}
.okayok-footer-title {
    font-size: 13px;
    font-weight: 600;
    color: var(--vp-c-text-1);
    margin: 0 0 12px;
}
.okayok-footer ul {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
    flex-wrap: wrap;
    gap: 8px 24px;
}
.okayok-footer a {
    font-size: 14px;
    color: var(--vp-c-text-2);
    transition: color 0.2s;
}
.okayok-footer a:hover {
    color: var(--vp-c-text-1);
}
</style>
