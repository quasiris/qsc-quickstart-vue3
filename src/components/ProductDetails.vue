<template>
  <v-dialog :model-value="!!product" max-width="880" max-height="min(80vh, 760px)" scrollable @update:model-value="!$event && $emit('close')">
    <v-card v-if="product" class="product-details">
      <v-card-title class="product-details__head">
        <span class="product-details__title">{{ title }}</span>
        <div class="product-details__switch" role="tablist" aria-label="View">
          <button v-for="option in VIEWS" :key="option.value" type="button" role="tab"
            :aria-selected="tab === option.value" :class="{ 'is-active': tab === option.value }"
            @click="tab = option.value">
            <v-icon :icon="option.icon" size="16"></v-icon>{{ option.label }}
          </button>
        </div>
        <div class="product-details__nav">
          <v-btn icon="mdi-chevron-left" variant="text" size="small" aria-label="Previous product"
            :disabled="!hasPrev" @click="$emit('prev')"></v-btn>
          <v-btn icon="mdi-chevron-right" variant="text" size="small" aria-label="Next product"
            :disabled="!hasNext" @click="$emit('next')"></v-btn>
          <v-btn icon="mdi-close" variant="text" size="small" aria-label="Close" @click="$emit('close')"></v-btn>
        </div>
      </v-card-title>
      <v-divider></v-divider>
      <v-card-text ref="body" class="product-details__body">
        <div v-if="tab === 'fields'" class="product-details__fields" :class="{ 'has-media': image }">
          <div v-if="image" class="product-details__media">
            <img :src="image" :alt="title" @error="$event.target.style.display = 'none'" />
          </div>
          <table class="product-details__table">
            <tbody>
              <tr v-for="row in rows" :key="row.key">
                <th>{{ row.key }}</th>
                <td>
                  <span v-if="row.kind === 'empty'" class="product-details__empty">–</span>
                  <a v-else-if="row.kind === 'link'" :href="row.value" target="_blank" rel="noopener"
                    class="product-details__link">{{ row.value }}</a>
                  <div v-else-if="row.kind === 'chips'" class="product-details__chips">
                    <span v-for="(item, index) in row.value" :key="index">{{ item }}</span>
                  </div>
                  <dl v-else-if="row.kind === 'attributes'" class="product-details__attributes">
                    <template v-for="(attribute, index) in row.value" :key="index">
                      <dt>{{ attribute.name }}</dt>
                      <dd>{{ attribute.value }}</dd>
                    </template>
                  </dl>
                  <div v-else-if="row.kind === 'html'" class="product-details__html" v-html="row.value"></div>
                  <code v-else-if="row.kind === 'json'" class="product-details__code">{{ row.value }}</code>
                  <template v-else>{{ row.value }}</template>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <pre v-else class="product-details__json"><span v-for="(token, index) in jsonTokens" :key="index"
          :class="token.type && 'json-' + token.type">{{ token.text }}</span></pre>
      </v-card-text>
      <v-divider></v-divider>
      <v-card-actions>
        <span class="product-details__id">ID {{ product.id }}</span>
        <v-spacer></v-spacer>
        <v-btn variant="text" @click="copyJson">{{ copied ? 'Copied' : 'Copy JSON' }}</v-btn>
        <v-btn v-if="externalUrl" :href="externalUrl" target="_blank" rel="noopener" variant="outlined" color="primary"
          append-icon="mdi-open-in-new">Open page</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script>
import { imageSrc } from "@/utils";

const HTML_TAG = /<\/?[a-z][a-z0-9]*[\s/>]/i;
const ALLOWED_TAGS = new Set(["B", "STRONG", "I", "EM", "U", "BR", "P", "UL", "OL", "LI"]);
const DROPPED_TAGS = new Set(["SCRIPT", "STYLE", "TEMPLATE", "NOSCRIPT"]);
const VIEWS = [
  { value: "fields", label: "Fields", icon: "mdi-table" },
  { value: "json", label: "JSON", icon: "mdi-code-braces" },
];

// Keeps only formatting tags without attributes: feed markup cannot run scripts or add links.
function sanitizeHtml(html) {
  const source = new DOMParser().parseFromString(html, "text/html").body;
  const target = document.implementation.createHTMLDocument("");
  const copy = (from, to) => {
    for (const node of from.childNodes) {
      if (node.nodeType === Node.TEXT_NODE) {
        to.appendChild(target.createTextNode(node.textContent));
      } else if (node.nodeType === Node.ELEMENT_NODE) {
        if (ALLOWED_TAGS.has(node.tagName)) copy(node, to.appendChild(target.createElement(node.tagName)));
        else if (!DROPPED_TAGS.has(node.tagName)) copy(node, to);
      }
    }
  };
  copy(source, target.body);
  return target.body.innerHTML;
}

export default {
  name: "ProductDetails",
  props: {
    product: { type: Object, default: null },
    hasPrev: { type: Boolean, default: false },
    hasNext: { type: Boolean, default: false },
  },
  emits: ["close", "prev", "next"],
  created() {
    this.VIEWS = VIEWS;
  },
  data() {
    return {
      tab: "fields",
      copied: false,
    };
  },
  computed: {
    raw() {
      return this.product?.origin || this.product?.document || {};
    },
    title() {
      return this.product?.document?.name || this.product?.id || "";
    },
    image() {
      const image = this.product?.document?.image;
      if (typeof image !== "string") return null;
      const src = imageSrc(image);
      return /^(https?:)?\/\//.test(src) ? src : null;
    },
    // Relative URLs would point to the quickstart host.
    externalUrl() {
      const url = this.product?.document?.url;
      return typeof url === "string" && /^https?:\/\//.test(url) ? url : null;
    },
    rows() {
      return Object.keys(this.raw).map(key => ({ key, ...this.formatValue(this.raw[key]) }));
    },
    json() {
      return JSON.stringify(this.raw, null, 2);
    },
    // Tokens instead of v-html: values are never rendered as markup.
    jsonTokens() {
      const tokens = [];
      const pattern = /("(?:\\.|[^"\\])*")(\s*:)?|\b(true|false)\b|\bnull\b|-?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?|[{}[\],]/g;
      let last = 0;
      for (const match of this.json.matchAll(pattern)) {
        if (match.index > last) tokens.push({ text: this.json.slice(last, match.index) });
        let type = "punct";
        if (match[1]) type = match[2] ? "key" : "string";
        else if (match[3]) type = "boolean";
        else if (match[0] === "null") type = "null";
        else if (/\d/.test(match[0])) type = "number";
        tokens.push({ text: match[0], type });
        last = match.index + match[0].length;
      }
      if (last < this.json.length) tokens.push({ text: this.json.slice(last) });
      return tokens;
    },
  },
  watch: {
    // Opening starts on Fields, browsing keeps the tab.
    product(current, previous) {
      if (!previous) this.tab = "fields";
      this.copied = false;
      if (this.$refs.body) this.$refs.body.$el.scrollTop = 0;
    },
  },
  mounted() {
    window.addEventListener("keydown", this.onKeydown);
  },
  beforeUnmount() {
    window.removeEventListener("keydown", this.onKeydown);
  },
  methods: {
    onKeydown(event) {
      if (!this.product || event.altKey || event.ctrlKey || event.metaKey) return;
      if (event.target.closest?.("input, textarea, select, [contenteditable]")) return;
      if (event.key === "ArrowLeft" && this.hasPrev) this.$emit("prev");
      else if (event.key === "ArrowRight" && this.hasNext) this.$emit("next");
    },
    formatValue(value) {
      if (value == null || value === "" || (Array.isArray(value) && !value.length)) return { kind: "empty" };
      if (Array.isArray(value) && value.every(v => v == null || typeof v !== "object")) {
        // "-" means "no value" in the feed
        return { kind: "chips", value: value.filter(v => v != null && v !== "" && v !== "-") };
      }
      // QSC attribute shape: [{ name, values, unit }]
      if (Array.isArray(value) && value.every(v => v && typeof v === "object" && "name" in v && "values" in v)) {
        return {
          kind: "attributes",
          value: value.map(v => ({
            name: v.name,
            value: [[].concat(v.values).join(" – "), v.unit].filter(Boolean).join(" "),
          })),
        };
      }
      if (typeof value === "object") return { kind: "json", value: JSON.stringify(value, null, 1) };
      const text = String(value);
      if (/^https?:\/\//.test(text)) return { kind: "link", value: text };
      if (HTML_TAG.test(text)) return { kind: "html", value: sanitizeHtml(text) };
      return { kind: "text", value: text };
    },
    async copyJson() {
      try {
        await navigator.clipboard.writeText(this.json);
        this.copied = true;
      } catch {
        // no clipboard without a secure context: copy from the JSON view
        this.tab = "json";
      }
    },
  },
};
</script>

<style scoped>
.product-details__head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
}
.product-details__title {
  flex: 1 1 240px;
  min-width: 0;
  white-space: normal;
  overflow-wrap: anywhere;
  line-height: 1.35;
}
.product-details__nav {
  display: flex;
  align-items: center;
  margin-right: -8px;
}
.product-details__body {
  padding-top: 16px;
}
.product-details__fields {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 20px;
  align-items: start;
}
.product-details__fields.has-media {
  grid-template-columns: minmax(0, 220px) minmax(0, 1fr);
}
.product-details__media {
  position: sticky;
  top: 0;
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 12px;
  border-radius: 10px;
  background: #f4f5f7;
}
.product-details__media img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  mix-blend-mode: multiply;
}
.product-details__table {
  width: 100%;
  border-collapse: collapse;
  font-size: 13px;
}
.product-details__table th,
.product-details__table td {
  padding: 5px 8px;
  border-bottom: 1px solid rgba(var(--v-theme-on-surface), 0.08);
  vertical-align: top;
  text-align: left;
  overflow-wrap: anywhere;
}
.product-details__table th {
  width: 32%;
  padding-top: 7px;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 12px;
  font-weight: 500;
  color: rgba(var(--v-theme-on-surface), 0.55);
}
.product-details__table tr:last-child th,
.product-details__table tr:last-child td {
  border-bottom: 0;
}
.product-details__empty {
  color: rgba(var(--v-theme-on-surface), 0.3);
}
.product-details__link {
  color: rgb(var(--v-theme-primary));
  text-decoration: none;
}
.product-details__link:hover {
  text-decoration: underline;
}
.product-details__chips {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}
.product-details__chips span {
  padding: 1px 8px;
  border-radius: 6px;
  background: rgba(var(--v-theme-on-surface), 0.06);
  font-size: 12px;
  line-height: 20px;
}
.product-details__attributes {
  display: grid;
  /* long names must not squeeze the values */
  grid-template-columns: fit-content(50%) minmax(0, 1fr);
  gap: 3px 12px;
  margin: 0;
}
.product-details__attributes dt {
  color: rgba(var(--v-theme-on-surface), 0.6);
}
.product-details__attributes dd {
  margin: 0;
}
.product-details__html :deep(p) {
  margin: 0 0 6px;
}
.product-details__html :deep(ul),
.product-details__html :deep(ol) {
  margin: 4px 0;
  padding-left: 18px;
}
.product-details__code {
  display: block;
  padding: 6px 8px;
  border-radius: 6px;
  background: rgba(var(--v-theme-on-surface), 0.05);
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 12px;
  white-space: pre-wrap;
}
.product-details__switch {
  display: inline-flex;
  flex-shrink: 0;
  padding: 3px;
  border-radius: 10px;
  background: rgba(var(--v-theme-on-surface), 0.06);
}
.product-details__switch button {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 5px 12px;
  border-radius: 7px;
  font-size: 13px;
  font-weight: 500;
  line-height: 1.4;
  color: rgba(var(--v-theme-on-surface), 0.65);
  transition: background 0.15s ease, color 0.15s ease;
}
.product-details__switch button:hover {
  color: rgb(var(--v-theme-on-surface));
}
.product-details__switch button.is-active {
  background: rgb(var(--v-theme-surface));
  color: rgb(var(--v-theme-primary));
  box-shadow: 0 1px 3px rgba(16, 24, 40, 0.15);
}
.product-details__switch button:focus-visible {
  outline: 2px solid rgb(var(--v-theme-primary));
  outline-offset: 1px;
}
.product-details__json {
  margin: 0;
  padding: 14px 16px;
  border-radius: 10px;
  background: #1e2430;
  color: #d4d9e2;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 12px;
  line-height: 1.5;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
.json-key { color: #8ab4f8; }
.json-string { color: #a5d6a7; }
.json-number { color: #f5b971; }
.json-boolean { color: #c792ea; }
.json-null { color: #c792ea; font-style: italic; }
.json-punct { color: #7f8a9c; }
.product-details__id {
  padding-left: 8px;
  font-size: 12px;
  color: rgba(var(--v-theme-on-surface), 0.55);
}
@media (max-width: 600px) {
  .product-details__fields.has-media {
    grid-template-columns: minmax(0, 1fr);
  }
  .product-details__media {
    position: static;
    max-width: 220px;
  }
}
</style>
