# Product Personalizer - Price Per Option Installation Guide

[![GitHub](https://img.shields.io/badge/GitHub-Installation%20Guide-blue)](https://github.com)
[![Shopify](https://img.shields.io/badge/Platform-Shopify-green)](https://shopify.com)

> Complete installation guide for Product Personalizer's Price Per Option feature

---

## 📋 Table of Contents

1. [Product Template](#1-product-template)
2. [Cart Template](#2-cart-template)
3. [Collection Template](#3-collection-template)
4. [Search Template](#4-search-template)
5. [Theme Layout / Header Bar](#5-theme-layout--header-bar)

---

## 1. Product Template

**Location:** Between the variants and quantity selector / submit button (or where desired within the add to cart form)

### Code to Add:

```liquid
<div id="pplr-{{ product.id }}" data-id="{{ product.id }}" class="product-personalizer" data-handle="{{product.handle}}"></div>
```

### 📝 Note:
The add to cart form is sometimes stored outside of the product template file in the **Snippets** section (usually in `short-form.liquid` or `product-form.liquid`). If so, install the snippet there instead.

---

## 2. Cart Template

### Step 1: Add Data Attributes

**Location:** Right after `{% for item in cart.items %}`

Add this code inside the following `<tr>` / `<div>` / `<li>` / etc tag (whatever HTML element wraps each cart item):

```liquid
data-line="{{ forloop.index }}" data_pplr_row="{{ forloop.index }}"
```

### Step 2: Add Cart Item Property Display

**Location:** Right after the item title (not the product image, the display title)

```liquid
<span class="pplr_cart_item_property" data-line="{{item.index}}"></span>
```

### ⚠️ Important:
If the theme already adds line item properties, comment them out with a note they're removed for Product Personalizer. The helper we just added will display them and has the added benefit of properly distinguishing public and private line item properties (most themes don't do this).

### Step 3: Replace Item Prices

Replace any item prices with:

**Before:**
```liquid
{{ item.price | money }}
```

**After:**
```liquid
<span class='pplr_item_price' data-line='{{item.index}}'>{{ item.price | money }}</span>
```

### Step 4: Replace Line Item Prices

Replace any line item (all quantities) prices with:

**Before:**
```liquid
{{ item.line_price | money }}
```

**After:**
```liquid
<span class='pplr_item_line_price' data-line='{{item.index}}'>{{ item.line_price | money }}</span>
```

---

## 3. Collection Template

**Location:** Find any "for" loops for products in the collection

Add this snippet **right after** the opening of the loop:

```liquid
{% for product in collection.products %}
  {% if product.type == 'PPLR_HIDDEN_PRODUCT' %}{% continue %}{% endif %}
  
  <!-- Rest of your product loop code -->
{% endfor %}
```

### 📝 Notes:
- You may also need to do this if the collection shows a list of product types in a dropdown
- Replace `product.type` with whatever is needed to skip our type
- Sometimes there are **multiple collection templates** — this change should be applied to each template

---

## 4. Search Template

**Location:** Find any "for" loops for items in the search results

Add this snippet **right after** the opening of the loop:

```liquid
{% for item in search.results %}
  {% if item.type == 'PPLR_HIDDEN_PRODUCT' %}{% continue %}{% endif %}
  
  <!-- Rest of your search results code -->
{% endfor %}
```

---

## 5. Theme Layout / Header Bar

**Location:** Main `Layout > theme.liquid` file (or in some themes, `Snippets > header-bar.liquid`)

Replace any instances of cart item count:

**Before:**
```liquid
{{ cart.item_count }}
```

**After:**
```liquid
<span class='pplr_cart_count'>{{ cart.item_count }}</span>
```

---

## ✅ Installation Complete!

After completing all 5 steps, your Product Personalizer Price Per Option installation should be complete. Test all functionality to ensure everything works correctly.

---

## 📞 Support

If you encounter any issues during installation:

- **Email Support:** [support@product-personalizer.zendesk.com](mailto:support@product-personalizer.zendesk.com)
- **Official Website:** [https://productpersonalizer.com/](https://productpersonalizer.com/)
- **Documentation:** [Visit our website for comprehensive guides and tutorials](https://productpersonalizer.com/docs/)

---

---

**Last Updated:** January 2026
