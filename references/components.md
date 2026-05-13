# Mesa Components — JSX Reference

> All components assume the CSS tokens from `design-tokens.md` are loaded.
> They are written as self-contained React functional components.

---

## Table of Contents
1. [Icon](#icon) — Minimal stroke SVG set
2. [FoodArt](#foodart) — CSS gradient food placeholders
3. [Badge](#badge) — Pill labels
4. [Stars + Price + Counter](#atoms) — Atomic display components
5. [Navbar + SearchPalette](#navbar) — Top navigation
6. [ProductCard](#productcard) — Food item card
7. [CategoryRail](#categoryrail) — Horizontal category pills
8. [Filters](#filters) — Toggle filter chips
9. [SectionHeader](#sectionheader) — Section titles
10. [CartDrawer](#cartdrawer) — Slide-in cart panel
11. [CheckoutScreen](#checkoutscreen) — 3-step checkout
12. [Dashboard](#dashboard) — Order tracking + stats
13. [Empty States](#emptystates)

---

## Icon
Minimal 24×24 stroke SVG icon set. Pass `name`, `size`, `stroke`.

```jsx
const Icon = ({ name, size = 20, stroke = 1.6, ...rest }) => {
  const p = { width: size, height: size, viewBox: "0 0 24 24",
    fill: "none", stroke: "currentColor", strokeWidth: stroke,
    strokeLinecap: "round", strokeLinejoin: "round", ...rest };
  const icons = {
    "search":      <><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></>,
    "bag":         <><path d="M6 8h12l-1 12.5a2 2 0 0 1-2 1.5H9a2 2 0 0 1-2-1.5L6 8z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/></>,
    "user":        <><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/></>,
    "close":       <path d="M6 6l12 12M6 18L18 6"/>,
    "arrow-right": <path d="M5 12h14M13 5l7 7-7 7"/>,
    "plus":        <path d="M12 5v14M5 12h14"/>,
    "minus":       <path d="M5 12h14"/>,
    "heart":       <path d="M12 20s-7-4.5-7-10a4 4 0 0 1 7-2.5A4 4 0 0 1 19 10c0 5.5-7 10-7 10z"/>,
    "star":        <path d="M12 2l2.9 6.1 6.6.6-5 4.7 1.5 6.5L12 16.8 5.9 19.9l1.5-6.5-5-4.7 6.6-.6L12 2z" fill="currentColor" stroke="none"/>,
    "clock":       <><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></>,
    "flame":       <path d="M12 22c4 0 7-3 7-7 0-2.5-1.5-4-3-6-1.5-2-1-4-1-4S9 7 8 11c-1 0-2-1-2-3 0 0-3 3-3 7 0 4 3 7 9 7z"/>,
    "leaf":        <><path d="M4 20c0-10 6-16 16-16 0 10-6 16-16 16z"/><path d="M4 20 14 10"/></>,
    "check":       <path d="M4 12l5 5L20 6"/>,
    "truck":       <><path d="M3 6h11v10H3zM14 10h4l3 3v3h-7"/><circle cx="7" cy="18" r="2"/><circle cx="17" cy="18" r="2"/></>,
    "sparkle":     <path d="M12 3v4M12 17v4M3 12h4M17 12h4M6 6l2.5 2.5M15.5 15.5 18 18M6 18l2.5-2.5M15.5 8.5 18 6"/>,
    "map":         <><path d="M12 22s-7-7-7-12a7 7 0 0 1 14 0c0 5-7 12-7 12z"/><circle cx="12" cy="10" r="3"/></>,
    "wallet":      <><path d="M3 8a2 2 0 0 1 2-2h12l4 4v8a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8z"/><circle cx="17" cy="13" r="1.4"/></>,
    "filter":      <path d="M4 6h16M7 12h10M10 18h4"/>,
    "trending":    <path d="M3 17 9 11l4 4 8-8M14 5h7v7"/>,
    "grid":        <><rect x="3" y="3" width="7" height="7" rx="1.5"/><rect x="14" y="3" width="7" height="7" rx="1.5"/><rect x="3" y="14" width="7" height="7" rx="1.5"/><rect x="14" y="14" width="7" height="7" rx="1.5"/></>,
    "chevron-down": <path d="m6 9 6 6 6-6"/>,
    "chevron-right": <path d="m9 6 6 6-6 6"/>,
    "arrow-up-right": <path d="M7 17 17 7M9 7h8v8"/>,
    "more":        null, // three dots — render manually
  };
  return <svg {...p}>{icons[name]}</svg>;
};
```

---

## FoodArt
CSS gradient food image placeholder. No real images needed.

```jsx
const FoodArt = ({ variant = "citrus", label, style, className = "" }) => (
  <div className={`food-art ${variant} ${className}`} style={style}>
    {label && <span className="label">{label}</span>}
  </div>
);
// variants: citrus | tomato | berry | green | cream | choco | matcha | purple
```

---

## Badge
Contextual pill label.

```jsx
const Badge = ({ children, kind = "default", style }) => {
  const styles = {
    default: { background: "rgba(20,16,12,0.07)", color: "var(--ink-1)" },
    brand:   { background: "var(--brand)", color: "white" },
    soft:    { background: "var(--brand-soft)", color: "var(--brand-ink)" },
    yellow:  { background: "rgba(255,201,58,0.22)", color: "#7A5500" },
    red:     { background: "rgba(230,57,70,0.12)", color: "#A21321" },
    leaf:    { background: "rgba(94,138,58,0.14)", color: "#3D5E22" },
    dark:    { background: "var(--ink-1)", color: "white" },
  };
  return (
    <span style={{
      display: "inline-flex", alignItems: "center", gap: 6,
      height: 24, padding: "0 10px", borderRadius: 999,
      fontSize: 11.5, fontWeight: 600, letterSpacing: "-0.005em",
      ...styles[kind], ...style,
    }}>{children}</span>
  );
};
```

---

## Atoms

```jsx
// Star rating display
const Stars = ({ value, size = 12 }) => (
  <span style={{ color: "var(--warm-yellow)", display: "inline-flex", alignItems: "center", gap: 3 }}>
    <Icon name="star" size={size} />
    <span style={{ color: "var(--ink-1)", fontWeight: 600, fontSize: 13 }} className="num">
      {value.toFixed(1)}
    </span>
  </span>
);

// Price display with currency prefix
const Price = ({ value, size = 18, color = "var(--ink-1)" }) => (
  <span className="num" style={{ fontWeight: 600, fontSize: size, color, letterSpacing: "-0.02em" }}>
    <span style={{ fontSize: size * 0.7, marginRight: 2, opacity: 0.6 }}>$</span>
    {value.toFixed(2)}
  </span>
);

// Quantity counter
const Counter = ({ value, onChange, min = 1, max = 99, size = "md" }) => {
  const h = size === "sm" ? 32 : 40;
  return (
    <div style={{ display: "inline-flex", alignItems: "center",
      background: "var(--surface)", borderRadius: 999, height: h, padding: 4 }}>
      <button onClick={() => onChange(Math.max(min, value - 1))}
        style={{ width: h - 8, height: h - 8, borderRadius: 999, background: "var(--bg-elevated)",
          display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
        <Icon name="minus" size={14}/>
      </button>
      <span className="num" style={{ minWidth: 28, textAlign: "center", fontWeight: 600, fontSize: size === "sm" ? 13 : 15 }}>
        {value}
      </span>
      <button onClick={() => onChange(Math.min(max, value + 1))}
        style={{ width: h - 8, height: h - 8, borderRadius: 999, background: "var(--brand)",
          color: "white", display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
        <Icon name="plus" size={14}/>
      </button>
    </div>
  );
};
```

---

## Navbar

Floating glass pill, scroll-reactive shadow, search + cart icons.

```jsx
function Navbar({ screen, setScreen, cartCount, openCart, openSearch }) {
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > 12);
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, []);

  return (
    <div style={{ position: "fixed", top: 16, left: 0, right: 0, zIndex: 80,
      display: "flex", justifyContent: "center", padding: "0 16px", pointerEvents: "none" }}>
      <nav className="glass" style={{
        pointerEvents: "auto",
        display: "flex", alignItems: "center", gap: 8,
        height: 60, padding: "8px 10px 8px 18px", borderRadius: 999,
        width: "min(1180px, 100%)",
        transition: "box-shadow 320ms var(--ease-out)",
        boxShadow: scrolled
          ? "0 14px 40px rgba(20,16,12,0.10), inset 0 1px 0 rgba(255,255,255,0.6)"
          : "0 6px 18px rgba(20,16,12,0.05), inset 0 1px 0 rgba(255,255,255,0.6)",
      }}>
        {/* Logo */}
        <button onClick={() => setScreen("home")} style={{ display: "inline-flex", alignItems: "center", gap: 10, paddingRight: 12, marginRight: 4 }}>
          <span style={{ width: 28, height: 28, borderRadius: 9,
            background: "linear-gradient(135deg, #FF9933, #FF7A00)",
            display: "inline-flex", alignItems: "center", justifyContent: "center",
            boxShadow: "0 4px 12px rgba(255,122,0,0.4)" }}>
            <span style={{ width: 6, height: 6, borderRadius: 999, background: "white" }}/>
          </span>
          <span className="t-display" style={{ fontSize: 19 }}>Mesa</span>
        </button>

        {/* Nav links */}
        <div className="hide-mobile" style={{ display: "flex", gap: 2 }}>
          {[["home","Inicio"],["menu","Menú"],["checkout","Checkout"],["dashboard","Dashboard"]].map(([id, label]) => (
            <button key={id} onClick={() => setScreen(id)} style={{
              height: 36, padding: "0 14px", borderRadius: 999, fontSize: 14, fontWeight: 500,
              color: screen === id ? "var(--ink-1)" : "var(--ink-2)",
              background: screen === id ? "rgba(20,16,12,0.06)" : "transparent",
              transition: "all 180ms",
            }}>{label}</button>
          ))}
        </div>

        <div style={{ flex: 1 }}/>

        {/* Search */}
        <button onClick={openSearch} className="hide-mobile" style={{
          display: "inline-flex", alignItems: "center", gap: 10,
          height: 40, padding: "0 16px 0 14px", background: "rgba(20,16,12,0.05)",
          borderRadius: 999, color: "var(--ink-3)", fontSize: 13.5, minWidth: 200,
        }}>
          <Icon name="search" size={16}/>
          <span>Buscar comida, chefs…</span>
          <span style={{ flex: 1 }}/>
          <span className="t-mono" style={{ fontSize: 10, padding: "2px 6px",
            background: "rgba(255,255,255,0.7)", borderRadius: 5 }}>⌘K</span>
        </button>

        {/* Cart */}
        <button onClick={openCart} style={{ position: "relative", width: 44, height: 44,
          borderRadius: 999, background: "rgba(20,16,12,0.04)",
          display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
          <Icon name="bag" size={18}/>
          {cartCount > 0 && (
            <span style={{ position: "absolute", top: 6, right: 6, width: 16, height: 16,
              borderRadius: 999, background: "var(--brand)", color: "white",
              fontSize: 9, fontWeight: 700, display: "flex", alignItems: "center", justifyContent: "center" }}>
              {cartCount}
            </span>
          )}
        </button>
      </nav>
    </div>
  );
}
```

---

## ProductCard

Full interactive card: hover lift, favorite toggle, art, chef meta, price, add-to-cart.

```jsx
function ProductCard({ product, onAdd, onOpen }) {
  const [hover, setHover] = useState(false);
  const [fav, setFav] = useState(false);
  return (
    <article
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      onClick={() => onOpen(product)}
      style={{
        background: "var(--bg-elevated)", borderRadius: 24, padding: 14,
        boxShadow: hover ? "var(--shadow-lg)" : "var(--shadow-sm)",
        transform: hover ? "translateY(-4px)" : "translateY(0)",
        transition: "all 360ms var(--ease-out)",
        cursor: "pointer", position: "relative",
        display: "flex", flexDirection: "column",
      }}
    >
      {/* Art */}
      <div style={{ position: "relative", marginBottom: 14 }}>
        <FoodArt variant={product.art} style={{
          width: "100%", aspectRatio: "1 / 1", borderRadius: 18,
          transform: hover ? "scale(1.02)" : "scale(1)",
          transition: "transform 480ms var(--ease-out)",
        }}/>
        {/* Fav button */}
        <button onClick={(e) => { e.stopPropagation(); setFav(!fav); }} style={{
          position: "absolute", top: 10, right: 10,
          width: 36, height: 36, borderRadius: 999,
          background: "rgba(255,255,255,0.86)", backdropFilter: "blur(10px)",
          display: "inline-flex", alignItems: "center", justifyContent: "center",
          color: fav ? "var(--warm-red)" : "var(--ink-2)",
          transition: "all 200ms",
        }}>
          <Icon name="heart" size={16} {...(fav ? { fill: "currentColor" } : {})}/>
        </button>
        {product.tag && (
          <div style={{ position: "absolute", top: 10, left: 10 }}>
            <Badge kind={product.tag === "Vegano" ? "leaf" : product.tag === "Premium" ? "dark" : "soft"}>
              {product.tag}
            </Badge>
          </div>
        )}
      </div>

      {/* Meta */}
      <div style={{ display: "flex", alignItems: "center", gap: 6, marginBottom: 6, fontSize: 12, color: "var(--ink-3)" }}>
        <span>{product.chef}</span>
        <span style={{ width: 3, height: 3, borderRadius: 999, background: "var(--ink-4)" }}/>
        <Icon name="clock" size={11}/>
        <span className="num">{product.eta} min</span>
      </div>
      <h3 style={{ margin: 0, fontSize: 16.5, fontWeight: 600, letterSpacing: "-0.01em",
        lineHeight: 1.2, textWrap: "balance" }}>{product.name}</h3>

      {/* Price + Add */}
      <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginTop: 14 }}>
        <div>
          <Price value={product.price} size={18}/>
          <div style={{ fontSize: 11.5, color: "var(--ink-3)", marginTop: 2,
            display: "flex", alignItems: "center", gap: 4 }}>
            <Stars value={product.rating} size={11}/>
            <span style={{ opacity: 0.6 }}>· {product.reviews}</span>
          </div>
        </div>
        <button onClick={(e) => { e.stopPropagation(); onAdd(product); }} style={{
          width: 44, height: 44, borderRadius: 999,
          background: "var(--brand)", color: "white",
          display: "inline-flex", alignItems: "center", justifyContent: "center",
          boxShadow: "0 8px 20px rgba(255,122,0,0.32)",
          transition: "all 220ms var(--ease-out)",
          transform: hover ? "scale(1.08)" : "scale(1)",
        }}>
          <Icon name="plus" size={18}/>
        </button>
      </div>
    </article>
  );
}
```

---

## CategoryRail

Horizontal scrollable pill buttons with icons.

```jsx
function CategoryRail({ active, onChange, categories }) {
  return (
    <section style={{ padding: "32px 0 16px" }}>
      <div className="container">
        <div style={{ display: "flex", gap: 10, overflowX: "auto", padding: "4px 0" }}>
          {categories.map(c => {
            const isActive = active === c.id;
            return (
              <button key={c.id} onClick={() => onChange(c.id)} style={{
                display: "inline-flex", alignItems: "center", gap: 10,
                height: 52, padding: "0 20px", borderRadius: 999,
                background: isActive ? "var(--ink-1)" : "var(--bg-elevated)",
                color: isActive ? "white" : "var(--ink-1)",
                border: isActive ? "1px solid var(--ink-1)" : "1px solid var(--line)",
                boxShadow: isActive ? "0 10px 28px rgba(20,16,12,0.18)" : "var(--shadow-xs)",
                fontWeight: 500, fontSize: 14, whiteSpace: "nowrap",
                transition: "all 220ms var(--ease-out)",
                transform: isActive ? "translateY(-2px)" : "translateY(0)",
              }}>
                <Icon name={c.icon} size={16}/>
                {c.label}
              </button>
            );
          })}
        </div>
      </div>
    </section>
  );
}
```

---

## Filters

Toggle filter chips row.

```jsx
function Filters({ filters, setFilters }) {
  const opts = [
    { k: "fast",     label: "Bajo 20 min", icon: "clock" },
    { k: "vegan",    label: "Vegano",       icon: "leaf" },
    { k: "trending", label: "Trending",     icon: "trending" },
    { k: "newOnly",  label: "Nuevos",       icon: "sparkle" },
  ];
  return (
    <div style={{ display: "flex", gap: 10, alignItems: "center", flexWrap: "wrap", padding: "14px 0" }}>
      <span className="t-mono" style={{ fontSize: 11, color: "var(--ink-3)",
        letterSpacing: "0.08em", textTransform: "uppercase", marginRight: 6 }}>Filtros</span>
      {opts.map(({ k, label, icon }) => (
        <button key={k} onClick={() => setFilters({ ...filters, [k]: !filters[k] })} style={{
          display: "inline-flex", alignItems: "center", gap: 8,
          height: 38, padding: "0 14px", borderRadius: 999,
          background: filters[k] ? "var(--brand-soft)" : "var(--bg-elevated)",
          color: filters[k] ? "var(--brand-ink)" : "var(--ink-1)",
          border: "1px solid " + (filters[k] ? "transparent" : "var(--line)"),
          fontSize: 13, fontWeight: 500, transition: "all 180ms",
        }}>
          <Icon name={icon} size={14}/>
          {label}
          {filters[k] && <Icon name="check" size={13}/>}
        </button>
      ))}
    </div>
  );
}
```

---

## SectionHeader

```jsx
function SectionHeader({ eyebrow, title, link, onLinkClick }) {
  return (
    <div style={{ display: "flex", alignItems: "end", justifyContent: "space-between", gap: 20, flexWrap: "wrap" }}>
      <div>
        <div className="section-eyebrow">{eyebrow}</div>
        <h2 className="t-display" style={{ margin: "8px 0 0", fontSize: "clamp(28px, 3.4vw, 44px)" }}>{title}</h2>
      </div>
      {link && (
        <button onClick={onLinkClick} style={{ display: "inline-flex", alignItems: "center", gap: 6,
          fontSize: 14, fontWeight: 500, color: "var(--ink-1)" }}>
          {link} <Icon name="arrow-right" size={14}/>
        </button>
      )}
    </div>
  );
}
```

---

## CartDrawer

Slide-in panel from the right.

```jsx
function CartDrawer({ open, onClose, items, setItems, onCheckout }) {
  const subtotal = items.reduce((s, i) => s + i.price * i.qty, 0);
  const delivery = items.length ? 2.90 : 0;
  const service  = subtotal * 0.05;
  const total    = subtotal + delivery + service;

  return (
    <>
      {/* Backdrop */}
      <div onClick={onClose} style={{
        position: "fixed", inset: 0, zIndex: 90,
        background: open ? "rgba(20,16,12,0.32)" : "transparent",
        backdropFilter: open ? "blur(4px)" : "none",
        pointerEvents: open ? "auto" : "none",
        transition: "all 320ms var(--ease-out)",
      }}/>
      {/* Panel */}
      <aside style={{
        position: "fixed", top: 0, right: 0, bottom: 0, zIndex: 100,
        width: "min(460px, 100vw)", background: "var(--bg-elevated)",
        boxShadow: "-30px 0 80px rgba(20,16,12,0.18)",
        transform: open ? "translateX(0)" : "translateX(105%)",
        transition: "transform 460ms var(--ease-out)",
        display: "flex", flexDirection: "column",
      }}>
        <header style={{ padding: "22px 24px 18px",
          display: "flex", alignItems: "center", justifyContent: "space-between",
          borderBottom: "1px solid var(--line)" }}>
          <div>
            <div className="t-mono" style={{ fontSize: 11, color: "var(--ink-3)",
              letterSpacing: "0.08em", textTransform: "uppercase" }}>Tu pedido</div>
            <h2 className="t-display" style={{ margin: "4px 0 0", fontSize: 24 }}>
              Carrito <span className="num" style={{ color: "var(--ink-3)" }}>· {items.length}</span>
            </h2>
          </div>
          <button onClick={onClose} style={{ width: 38, height: 38, borderRadius: 999,
            background: "var(--surface)", display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
            <Icon name="close" size={16}/>
          </button>
        </header>

        <div style={{ flex: 1, overflow: "auto", padding: "12px 16px" }}>
          {items.length === 0 && (
            <div style={{ textAlign: "center", padding: "60px 24px" }}>
              <div style={{ fontSize: 48, marginBottom: 16 }}>🛒</div>
              <div style={{ fontWeight: 600, fontSize: 18, marginBottom: 8 }}>Tu carrito está vacío</div>
              <div style={{ color: "var(--ink-3)", fontSize: 14 }}>Agrega algo delicioso para comenzar</div>
            </div>
          )}
          {items.map(item => (
            <div key={item.id} style={{ display: "flex", alignItems: "center", gap: 14,
              padding: "14px 8px", borderBottom: "1px solid var(--line)" }}>
              <FoodArt variant={item.art} style={{ width: 64, height: 64, borderRadius: 16, flexShrink: 0 }}/>
              <div style={{ flex: 1 }}>
                <div style={{ fontWeight: 600, fontSize: 14.5 }}>{item.name}</div>
                <Price value={item.price} size={13}/>
              </div>
              <Counter value={item.qty}
                onChange={(q) => setItems(items.map(i => i.id === item.id ? {...i, qty: q} : i).filter(i => i.qty > 0))}
                size="sm"/>
            </div>
          ))}
        </div>

        {items.length > 0 && (
          <footer style={{ padding: "18px 24px 24px", borderTop: "1px solid var(--line)",
            background: "rgba(247,242,234,0.5)" }}>
            {[["Subtotal", subtotal], ["Envío", delivery], ["Servicio (5%)", service]].map(([l, v]) => (
              <div key={l} style={{ display: "flex", justifyContent: "space-between",
                fontSize: 13.5, color: "var(--ink-2)", marginBottom: 8 }}>
                <span>{l}</span>
                <Price value={v} size={13.5}/>
              </div>
            ))}
            <div className="divider" style={{ margin: "12px 0" }}/>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16 }}>
              <span style={{ fontWeight: 600, fontSize: 15 }}>Total</span>
              <Price value={total} size={24}/>
            </div>
            <button onClick={onCheckout} className="btn btn-primary btn-lg" style={{ width: "100%" }}>
              Ir al checkout <Icon name="arrow-right" size={16}/>
            </button>
          </footer>
        )}
      </aside>
    </>
  );
}
```

---

## Ambient Background

Always include this as the first child of the app root:

```jsx
<div className="ambient"/>
```

---

## Hero Layout Pattern

```jsx
// Two-column hero: copy on left, floating visual card on right
<section style={{ padding: "140px 0 60px" }}>
  <div className="container" style={{
    display: "grid", gridTemplateColumns: "1.05fr 0.95fr",
    gap: 60, alignItems: "center",
  }}>
    {/* Copy */}
    <div className="stagger">
      {/* Season badge */}
      <div style={{ display: "inline-flex", alignItems: "center", gap: 10, marginBottom: 24 }}>
        <span style={{ display: "inline-flex", alignItems: "center", gap: 8,
          padding: "6px 12px 6px 8px", borderRadius: 999,
          background: "var(--bg-elevated)", border: "1px solid var(--line)",
          boxShadow: "var(--shadow-xs)", fontSize: 13 }}>
          <span style={{ width: 22, height: 22, borderRadius: 999, background: "var(--brand)",
            color: "white", display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
            <Icon name="sparkle" size={12}/>
          </span>
          <span style={{ fontWeight: 500 }}>Nueva temporada · 2026</span>
        </span>
      </div>

      {/* Headline */}
      <h1 className="t-display" style={{ fontSize: "clamp(48px, 6.4vw, 92px)", margin: "0 0 24px" }}>
        Comida que llega<br/>
        <span style={{ background: "linear-gradient(135deg, #FF9933 0%, #FF5E00 100%)",
          WebkitBackgroundClip: "text", backgroundClip: "text", color: "transparent" }}>
          en su mejor momento.
        </span>
      </h1>

      {/* Subhead */}
      <p style={{ fontSize: 19, color: "var(--ink-2)", margin: "0 0 36px",
        maxWidth: 520, lineHeight: 1.45, letterSpacing: "-0.005em" }}>
        Una curaduría de cocinas independientes, preparadas al momento.
      </p>

      {/* CTAs */}
      <div style={{ display: "flex", gap: 12, marginBottom: 40 }}>
        <button className="btn btn-primary btn-lg">
          Pedir ahora <Icon name="arrow-right" size={16}/>
        </button>
        <button className="btn btn-glass btn-lg">
          <Icon name="map" size={16}/> Cómo funciona
        </button>
      </div>

      {/* Trust stats */}
      <div style={{ display: "flex", gap: 28, alignItems: "center", flexWrap: "wrap" }}>
        {[["18 min", "entrega promedio"], ["4.9", "rating App Store", true], ["42", "cocinas curadas"]]
          .map(([n, label, star]) => (
          <div key={label}>
            <div style={{ display: "flex", alignItems: "center", gap: 4 }}>
              {star && <Icon name="star" size={14} style={{ color: "var(--warm-yellow)" }}/>}
              <span className="t-display num" style={{ fontSize: 22 }}>{n}</span>
            </div>
            <div style={{ fontSize: 12, color: "var(--ink-3)", marginTop: 2 }}>{label}</div>
          </div>
        ))}
      </div>
    </div>

    {/* Hero Visual — floating card */}
    <div style={{ position: "relative", aspectRatio: "1 / 1.05" }}>
      <div style={{ position: "absolute", inset: "4% 6% 12% 4%",
        borderRadius: 36, boxShadow: "var(--shadow-float)",
        transform: "rotate(-2deg)", overflow: "hidden",
        transition: "all 480ms var(--ease-out)" }}>
        <FoodArt variant="citrus" style={{ width: "100%", height: "100%" }}/>
      </div>

      {/* Floating product chip */}
      <div className="glass" style={{ position: "absolute", left: "8%", bottom: "8%",
        padding: 14, borderRadius: 24, display: "flex", alignItems: "center", gap: 14,
        animation: "float-up 0.9s var(--ease-spring) 0.4s backwards" }}>
        <FoodArt variant="citrus" style={{ width: 56, height: 56, borderRadius: 16 }}/>
        <div style={{ flex: 1 }}>
          <div style={{ fontSize: 14, fontWeight: 600 }}>Bowl Tiger Mango</div>
          <div style={{ fontSize: 12, color: "var(--ink-3)" }}>18 min · ⭐ 4.9</div>
        </div>
        <button className="btn btn-primary btn-sm" style={{ padding: "0 12px", height: 34 }}>
          <Icon name="plus" size={14}/>
        </button>
      </div>

      {/* Floating delivery chip */}
      <div className="glass" style={{ position: "absolute", right: "-2%", top: "16%",
        padding: "12px 16px", borderRadius: 20, display: "flex", alignItems: "center", gap: 12,
        animation: "float-up 0.9s var(--ease-spring) 0.6s backwards" }}>
        <span style={{ width: 38, height: 38, borderRadius: 999, background: "var(--leaf)",
          color: "white", display: "inline-flex", alignItems: "center", justifyContent: "center" }}>
          <Icon name="truck" size={18}/>
        </span>
        <div>
          <div style={{ fontSize: 11, color: "var(--ink-3)" }}>Tu pedido llega</div>
          <div style={{ fontSize: 14, fontWeight: 600 }}>en <span className="num">14</span> min</div>
        </div>
      </div>
    </div>
  </div>
</section>
```
