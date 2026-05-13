# Mesa Responsive Patterns — Layout Code Reference

> Concrete JSX/CSS patterns for switching between mobile and desktop layouts.
> Always use `useBreakpoint()` — never media queries in JS, never hardcoded widths.

---

## useBreakpoint (canonical implementation)

```jsx
function useBreakpoint() {
  const [w, setW] = useState(() =>
    typeof window !== "undefined" ? window.innerWidth : 1280
  );
  useEffect(() => {
    const fn = () => setW(window.innerWidth);
    window.addEventListener("resize", fn, { passive: true });
    return () => window.removeEventListener("resize", fn);
  }, []);
  return {
    isMobile:  w < 768,
    isTablet:  w >= 768 && w < 1024,
    isDesktop: w >= 1024,
    width: w,
  };
}
```

---

## Navbar — compact vs full

```jsx
function Navbar({ cartCount, user, onCart, onLogin, onSearch, screen, setScreen }) {
  const { isMobile } = useBreakpoint();
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => {
    const fn = () => setScrolled(window.scrollY > 12);
    window.addEventListener("scroll", fn, { passive: true });
    return () => window.removeEventListener("scroll", fn);
  }, []);

  return (
    <div style={{
      position: "fixed", top: 14, left: 0, right: 0, zIndex: 80,
      display: "flex", justifyContent: "center",
      padding: isMobile ? "0 12px" : "0 16px",
      pointerEvents: "none",
    }}>
      <nav className="glass" style={{
        pointerEvents: "auto",
        display: "flex", alignItems: "center",
        gap: isMobile ? 6 : 8,
        height: isMobile ? 52 : 58,
        padding: isMobile ? "6px 8px 6px 14px" : "8px 10px 8px 18px",
        borderRadius: 999,
        width: "min(1100px, 100%)",
        boxShadow: scrolled
          ? "0 14px 40px rgba(20,16,12,.10), inset 0 1px 0 rgba(255,255,255,.6)"
          : "0 6px 18px rgba(20,16,12,.05), inset 0 1px 0 rgba(255,255,255,.6)",
        transition: "box-shadow 320ms var(--ease)",
      }}>
        {/* Logo */}
        <button onClick={() => setScreen("home")} style={{
          display: "inline-flex", alignItems: "center", gap: 9,
          paddingRight: isMobile ? 8 : 14,
        }}>
          <span style={{
            width: isMobile ? 26 : 30, height: isMobile ? 26 : 30,
            borderRadius: 10, background: "linear-gradient(135deg,#FF9933,#FF7A00)",
            display: "inline-flex", alignItems: "center", justifyContent: "center",
            boxShadow: "0 4px 12px rgba(255,122,0,.4)",
          }}>
            <span style={{ width: 7, height: 7, borderRadius: 999, background: "white" }}/>
          </span>
          <span className="t-d" style={{ fontSize: isMobile ? 16 : 18, letterSpacing: "-.04em" }}>
            {CONFIG.brand}
          </span>
        </button>

        {/* Nav links — desktop only */}
        {!isMobile && (
          <div style={{ display: "flex", gap: 2 }}>
            {["home", "menu", "checkout"].map(s => (
              <button key={s} onClick={() => setScreen(s)} style={{
                height: 34, padding: "0 13px", borderRadius: 999,
                fontSize: 13.5, fontWeight: 500,
                background: screen === s ? "rgba(20,16,12,.05)" : "transparent",
                color: screen === s ? "var(--ink-1)" : "var(--ink-2)",
                transition: "all 180ms",
              }}>
                {{ home: "Inicio", menu: "Menú", checkout: "Checkout" }[s]}
              </button>
            ))}
          </div>
        )}

        <div style={{ flex: 1 }}/>

        {/* Search bar — desktop only */}
        {!isMobile && CONFIG.features.searchPalette && (
          <button onClick={onSearch} style={{
            display: "inline-flex", alignItems: "center", gap: 10,
            height: 38, padding: "0 14px",
            background: "rgba(20,16,12,.05)", borderRadius: 999,
            color: "var(--ink-3)", fontSize: 13, minWidth: 180,
            transition: "all 180ms",
          }}>
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
            Buscar…
            <span style={{ flex: 1 }}/>
            <span style={{ fontSize: 10, fontFamily: "var(--ff-m)", padding: "2px 6px",
              background: "rgba(255,255,255,.7)", borderRadius: 5 }}>⌘K</span>
          </button>
        )}

        {/* Location — desktop only */}
        {!isMobile && (
          <span style={{ fontSize: 12, color: "var(--ink-3)", marginLeft: 4 }}>📍 Mendoza</span>
        )}

        {/* Cart icon */}
        <button onClick={onCart} style={{
          position: "relative", width: isMobile ? 40 : 44, height: isMobile ? 40 : 44,
          borderRadius: 999, background: "rgba(20,16,12,.04)",
          display: "inline-flex", alignItems: "center", justifyContent: "center",
          transition: "background 180ms",
        }}>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M6 8h12l-1 12.5a2 2 0 0 1-2 1.5H9a2 2 0 0 1-2-1.5L6 8z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/></svg>
          {cartCount > 0 && (
            <span style={{
              position: "absolute", top: 7, right: 7,
              width: 16, height: 16, borderRadius: 999,
              background: "var(--brand)", color: "white",
              fontSize: 9, fontWeight: 700,
              display: "flex", alignItems: "center", justifyContent: "center",
            }}>{cartCount}</span>
          )}
        </button>

        {/* User — mobile: icon only, desktop: avatar or login button */}
        {!isMobile ? (
          <button onClick={user ? () => setScreen("profile") : onLogin} style={{
            display: "inline-flex", alignItems: "center", gap: 8,
            height: 38, padding: "0 14px", borderRadius: 999,
            background: user ? "var(--brand-soft)" : "var(--ink-1)",
            color: user ? "var(--brand-ink)" : "white",
            fontSize: 13.5, fontWeight: 500, transition: "all 180ms",
          }}>
            {user
              ? <><span style={{ width: 22, height: 22, borderRadius: 999, background: "var(--brand)", color: "white", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 10, fontWeight: 700 }}>{user.avatar}</span>{user.name.split(" ")[0]}</>
              : "Ingresar"
            }
          </button>
        ) : (
          <button onClick={user ? () => setScreen("profile") : onLogin} style={{
            width: 40, height: 40, borderRadius: 999,
            background: user ? "var(--brand-soft)" : "rgba(20,16,12,.04)",
            display: "flex", alignItems: "center", justifyContent: "center",
          }}>
            {user
              ? <span style={{ fontSize: 11, fontWeight: 700, color: "var(--brand)" }}>{user.avatar}</span>
              : <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/></svg>
            }
          </button>
        )}
      </nav>
    </div>
  );
}
```

---

## Cart — Drawer (desktop) vs Full Page (mobile)

```jsx
function Cart({ open, onClose, items, setItems, onCheckout, isMobile }) {
  // Mobile: always rendered as a full page (no fixed positioning)
  // Desktop: slide-in drawer from right

  const subtotal  = items.reduce((s, i) => s + i.price * i.qty, 0);
  const delivery  = subtotal >= CONFIG.freeDeliveryAt ? 0 : CONFIG.deliveryFee;
  const total     = subtotal + delivery;

  if (isMobile) {
    // Full-screen page — rendered inline in the screen router
    return (
      <div style={{ padding: "24px 18px 80px", minHeight: "100vh" }}>
        {/* ... cart content ... */}
      </div>
    );
  }

  // Desktop drawer
  return (
    <>
      <div onClick={onClose} style={{
        position: "fixed", inset: 0, zIndex: 90,
        background: open ? "rgba(20,16,12,.32)" : "transparent",
        backdropFilter: open ? "blur(4px)" : "none",
        pointerEvents: open ? "auto" : "none",
        transition: "all 320ms var(--ease)",
      }}/>
      <aside style={{
        position: "fixed", top: 0, right: 0, bottom: 0, zIndex: 100,
        width: 460, background: "var(--bg-el)",
        boxShadow: "-30px 0 80px rgba(20,16,12,.18)",
        transform: open ? "translateX(0)" : "translateX(105%)",
        transition: "transform 460ms var(--ease)",
        display: "flex", flexDirection: "column",
      }}>
        {/* ... same cart content ... */}
      </aside>
    </>
  );
}
```

---

## Login — Modal (desktop) vs Full Page (mobile)

```jsx
function AuthScreen({ open, onClose, onLogin, isMobile }) {
  const content = (
    <div style={{ padding: "28px 24px 36px" }}>
      {/* ... auth form content ... */}
    </div>
  );

  if (isMobile) {
    // Full-screen page
    return (
      <div style={{ minHeight: "100vh", background: "var(--bg)", padding: "80px 0 0" }}>
        {content}
      </div>
    );
  }

  // Desktop modal
  if (!open) return null;
  return (
    <div style={{
      position: "fixed", inset: 0, zIndex: 200,
      display: "flex", alignItems: "center", justifyContent: "center",
      padding: 16,
    }}>
      <div onClick={onClose} style={{
        position: "absolute", inset: 0,
        background: "rgba(20,16,12,.4)", backdropFilter: "blur(6px)",
      }}/>
      <div style={{
        position: "relative",
        background: "var(--bg-el)", borderRadius: 28,
        width: "min(420px, 100%)",
        boxShadow: "var(--sh-float)",
        animation: "float-up .35s var(--spring)",
      }}>
        {content}
      </div>
    </div>
  );
}
```

---

## Profile — Sidebar (desktop) vs Tabs (mobile)

```jsx
function ProfileScreen({ user, isMobile }) {
  const [tab, setTab] = useState("pedidos");
  const tabs = [["pedidos","Mis pedidos"], ["direcciones","Direcciones"], ["ajustes","Ajustes"]];

  const content = (
    <div style={{ flex: 1, padding: isMobile ? "0 18px 48px" : "0 0 48px" }}>
      {tab === "pedidos"     && <OrdersTab />}
      {tab === "direcciones" && <AddressesTab />}
      {tab === "ajustes"     && <SettingsTab />}
    </div>
  );

  if (isMobile) {
    return (
      <div>
        <AvatarCard user={user} isMobile={true}/>
        {/* Horizontal scrollable tabs */}
        <div style={{ display: "flex", gap: 6, padding: "16px 18px", overflowX: "auto" }}>
          {tabs.map(([id, label]) => (
            <button key={id} onClick={() => setTab(id)} style={{
              height: 36, padding: "0 16px", borderRadius: 999,
              fontSize: 13, fontWeight: 500, whiteSpace: "nowrap",
              background: tab === id ? "var(--ink-1)" : "var(--bg-el)",
              color: tab === id ? "white" : "var(--ink-2)",
              border: tab === id ? "none" : "1px solid var(--line)",
              transition: "all 200ms",
            }}>{label}</button>
          ))}
        </div>
        {content}
      </div>
    );
  }

  // Desktop: sidebar + content
  return (
    <div style={{ display: "flex", gap: 0, minHeight: "calc(100vh - 90px)", paddingTop: 90 }}>
      {/* Sidebar */}
      <div style={{
        width: 260, flexShrink: 0, padding: "32px 20px",
        borderRight: "1px solid var(--line)", position: "sticky",
        top: 90, height: "fit-content",
      }}>
        <AvatarCard user={user} isMobile={false}/>
        <div style={{ marginTop: 24, display: "flex", flexDirection: "column", gap: 4 }}>
          {tabs.map(([id, label]) => (
            <button key={id} onClick={() => setTab(id)} style={{
              height: 44, padding: "0 16px", borderRadius: "var(--r-md)",
              fontSize: 14, fontWeight: 500, textAlign: "left",
              background: tab === id ? "var(--brand-soft)" : "transparent",
              color: tab === id ? "var(--brand-ink)" : "var(--ink-2)",
              transition: "all 200ms",
            }}>{label}</button>
          ))}
        </div>
      </div>
      {/* Content */}
      <div style={{ flex: 1, padding: "32px 40px" }}>
        {content}
      </div>
    </div>
  );
}
```

---

## Product Modal — Bottom Sheet (mobile) vs Centered Modal (desktop)

```jsx
function ProductModal({ product, open, onClose, onAdd, isMobile }) {
  if (!open || !product) return null;

  const inner = (
    <div>
      <FoodArt variant={product.art} style={{
        width: "100%",
        aspectRatio: isMobile ? "4/3" : "16/9",
        borderRadius: isMobile ? "16px 16px 0 0" : "24px 24px 0 0",
      }}/>
      <div style={{ padding: "20px 24px 32px" }}>
        {/* product details, counter, CTA */}
      </div>
    </div>
  );

  if (isMobile) {
    return (
      <>
        <div onClick={onClose} style={{
          position: "fixed", inset: 0, zIndex: 90,
          background: "rgba(20,16,12,.4)", backdropFilter: "blur(4px)",
        }}/>
        <div style={{
          position: "fixed", left: 0, right: 0, bottom: 0, zIndex: 100,
          background: "var(--bg-el)",
          borderRadius: "28px 28px 0 0",
          maxHeight: "90vh", overflow: "auto",
          animation: "slide-up .4s var(--spring)",
        }}>
          {/* Drag handle */}
          <div style={{ display: "flex", justifyContent: "center", padding: "12px 0 0" }}>
            <div style={{ width: 36, height: 4, borderRadius: 999, background: "var(--line)" }}/>
          </div>
          {inner}
        </div>
      </>
    );
  }

  return (
    <>
      <div onClick={onClose} style={{
        position: "fixed", inset: 0, zIndex: 90,
        background: "rgba(20,16,12,.4)", backdropFilter: "blur(6px)",
      }}/>
      <div style={{
        position: "fixed", inset: 0, zIndex: 100,
        display: "flex", alignItems: "center", justifyContent: "center",
        padding: 24,
      }}>
        <div style={{
          background: "var(--bg-el)", borderRadius: 28,
          width: "min(680px, 100%)",
          boxShadow: "var(--sh-float)",
          animation: "float-up .35s var(--spring)",
          overflow: "hidden",
          maxHeight: "90vh", overflowY: "auto",
        }}>
          {inner}
        </div>
      </div>
    </>
  );
}
```

---

## Checkout — Accordion (mobile) vs 2-column (desktop)

```jsx
function CheckoutScreen({ cart, isMobile }) {
  const [step, setStep] = useState(1);

  if (isMobile) {
    return (
      <div style={{ padding: "100px 18px 48px" }}>
        {[1, 2, 3].map(n => (
          <div key={n} style={{
            background: "var(--bg-el)", borderRadius: 20, marginBottom: 12,
            overflow: "hidden", boxShadow: "var(--sh-sm)",
          }}>
            <button onClick={() => setStep(n === step ? 0 : n)} style={{
              width: "100%", padding: "16px 20px",
              display: "flex", alignItems: "center", gap: 14,
              background: "transparent",
            }}>
              <span style={{
                width: 28, height: 28, borderRadius: 999,
                background: step >= n ? "var(--brand)" : "var(--surface)",
                color: step >= n ? "white" : "var(--ink-3)",
                display: "flex", alignItems: "center", justifyContent: "center",
                fontSize: 12, fontWeight: 700, flexShrink: 0,
              }}>{step > n ? "✓" : n}</span>
              <span style={{ fontWeight: 600, fontSize: 15 }}>
                {["Entrega", "Pago", "Resumen"][n - 1]}
              </span>
              <span style={{ marginLeft: "auto", fontSize: 12, color: "var(--ink-3)" }}>
                {step === n ? "▲" : "▼"}
              </span>
            </button>
            {step === n && (
              <div style={{ padding: "0 20px 20px", animation: "float-up .25s var(--ease)" }}>
                {n === 1 && <AddressForm onSave={() => setStep(2)} />}
                {n === 2 && <PaymentForm onSave={() => setStep(3)} />}
                {n === 3 && <ReviewStep cart={cart} />}
              </div>
            )}
          </div>
        ))}
      </div>
    );
  }

  // Desktop: 2-column
  return (
    <div style={{
      display: "grid", gridTemplateColumns: "1fr 360px",
      gap: 32, maxWidth: 1100, margin: "0 auto",
      padding: "120px 28px 60px",
    }}>
      {/* Left: form steps */}
      <div>
        {/* Step 1 */}
        <StepCard n={1} title="Entrega" active={step >= 1}>
          <AddressForm onSave={() => setStep(Math.max(step, 2))} />
        </StepCard>
        {/* Step 2 */}
        {step >= 2 && (
          <StepCard n={2} title="Pago" active={step >= 2}>
            <PaymentForm onSave={() => setStep(3)} />
          </StepCard>
        )}
      </div>
      {/* Right: sticky order summary */}
      <div style={{ position: "sticky", top: 100, height: "fit-content" }}>
        <div style={{ background: "var(--bg-el)", borderRadius: 24, padding: 24, boxShadow: "var(--sh-md)" }}>
          <h3 className="t-d" style={{ margin: "0 0 16px", fontSize: 18 }}>Resumen</h3>
          {cart.map(item => (
            <div key={item.id} style={{ display: "flex", gap: 12, marginBottom: 12, alignItems: "center" }}>
              <FoodArt variant={item.art} style={{ width: 48, height: 48, borderRadius: 12, flexShrink: 0 }} />
              <div style={{ flex: 1 }}>
                <div style={{ fontSize: 13.5, fontWeight: 600 }}>{item.name}</div>
                <div style={{ fontSize: 12, color: "var(--ink-3)" }}>x{item.qty}</div>
              </div>
              <span className="num" style={{ fontWeight: 600, fontSize: 14 }}>
                {CONFIG.currency}{(item.price * item.qty).toLocaleString(CONFIG.locale)}
              </span>
            </div>
          ))}
          {/* totals + confirm button */}
        </div>
      </div>
    </div>
  );
}
```

---

## Hero — stacked (mobile) vs 2-column (desktop)

```jsx
function Hero({ onCta, isMobile }) {
  return (
    <section style={{ padding: isMobile ? "100px 0 40px" : "140px 0 60px" }}>
      <div className="container" style={{
        display: "grid",
        gridTemplateColumns: isMobile ? "1fr" : "1.05fr 0.95fr",
        gap: isMobile ? 40 : 60,
        alignItems: "center",
      }}>
        {/* Copy — always first on mobile */}
        <div className="stagger">
          <h1 className="t-d" style={{ fontSize: isMobile ? "clamp(38px,10vw,56px)" : "clamp(44px,5.8vw,82px)", margin: "0 0 20px" }}>
            {CONFIG.brandTagline}
          </h1>
          {/* ... subhead, CTAs, trust stats ... */}
        </div>

        {/* Visual — hidden below hero copy on mobile, side-by-side on desktop */}
        {!isMobile && (
          <div style={{ position: "relative", aspectRatio: "1/1.05" }}>
            {/* ... hero visual card + floating chips ... */}
          </div>
        )}
      </div>
    </section>
  );
}
```

---

## Product Grid — responsive columns

```jsx
function ProductGrid({ products, onAdd, onOpen }) {
  const { isMobile } = useBreakpoint();
  return (
    <div className="stagger" style={{
      display: "grid",
      gridTemplateColumns: isMobile
        ? "repeat(auto-fill, minmax(160px, 1fr))"
        : "repeat(auto-fill, minmax(248px, 1fr))",
      gap: isMobile ? 12 : 18,
    }}>
      {products.map(p => (
        <ProductCard key={p.id} product={p} onAdd={onAdd} onOpen={onOpen}/>
      ))}
    </div>
  );
}
```
