# Mesa Interactive Patterns — Forms, Inputs, Cart State & Auth

> This file extends `components.md` with all **functional/interactive** patterns.
> Always read this alongside `components.md` and `design-tokens.md`.

---

## Table of Contents
1. [Input System](#input-system) — Text, email, password, textarea, select
2. [Form Validation](#form-validation) — Error states, success, helper text
3. [Cart State Management](#cart-state) — Hook, persistence, add/remove/qty
4. [Auth Flow](#auth-flow) — Login, register, forgot password modals
5. [Address Form](#address-form) — Delivery address with province/city
6. [Payment Form](#payment-form) — Card input, MercadoPago, cash
7. [Search Input](#search-input) — Live search with debounce
8. [Quantity Selector](#quantity-selector) — In-card and standalone
9. [Toast Notifications](#toast) — Success, error, info feedback
10. [Loading States](#loading) — Skeletons, spinners, button loading
11. [Empty States](#empty-states) — Cart, search, orders, results
12. [Global App State Pattern](#global-state) — Context + useReducer scaffold

---

## Input System

All inputs follow this visual contract:
- Background: `var(--surface)` at rest → `var(--bg-elevated)` on focus
- Border: `transparent` at rest → `var(--brand)` on focus
- Focus ring: `box-shadow: 0 0 0 4px rgba(255,122,0,0.12)`
- Error state: border `var(--warm-red)`, ring `rgba(230,57,70,0.12)`
- Height: 48px standard, 44px compact
- Border-radius: `var(--r-sm)` (12px)

```jsx
// Base Input — use for all text-like fields
function Input({ label, id, error, helper, icon, suffix, ...props }) {
  const [focused, setFocused] = useState(false);
  const hasError = Boolean(error);
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
      {label && (
        <label htmlFor={id} style={{
          fontSize: 13, fontWeight: 500, color: "var(--ink-2)",
          letterSpacing: "-0.005em",
        }}>{label}</label>
      )}
      <div style={{ position: "relative" }}>
        {icon && (
          <span style={{
            position: "absolute", left: 14, top: "50%", transform: "translateY(-50%)",
            color: focused ? "var(--brand)" : "var(--ink-3)",
            transition: "color 180ms", pointerEvents: "none",
          }}>{icon}</span>
        )}
        <input
          id={id}
          onFocus={() => setFocused(true)}
          onBlur={() => setFocused(false)}
          style={{
            width: "100%", height: 48, padding: icon ? "0 16px 0 42px" : "0 16px",
            background: focused ? "var(--bg-elevated)" : "var(--surface)",
            border: `1.5px solid ${hasError ? "var(--warm-red)" : focused ? "var(--brand)" : "transparent"}`,
            borderRadius: "var(--r-sm)",
            fontSize: 15, color: "var(--ink-1)",
            outline: "none",
            boxShadow: focused
              ? hasError
                ? "0 0 0 4px rgba(230,57,70,0.12)"
                : "0 0 0 4px rgba(255,122,0,0.12)"
              : "none",
            transition: "all 180ms var(--ease)",
            fontFamily: "var(--ff-b)",
          }}
          {...props}
        />
        {suffix && (
          <span style={{ position: "absolute", right: 14, top: "50%", transform: "translateY(-50%)",
            color: "var(--ink-3)", fontSize: 13 }}>{suffix}</span>
        )}
      </div>
      {(error || helper) && (
        <span style={{
          fontSize: 12.5,
          color: hasError ? "var(--warm-red)" : "var(--ink-3)",
          display: "flex", alignItems: "center", gap: 5,
        }}>
          {hasError && <span>⚠</span>}
          {error || helper}
        </span>
      )}
    </div>
  );
}

// Password Input — toggleable visibility
function PasswordInput({ label, id, error, ...props }) {
  const [show, setShow] = useState(false);
  return (
    <Input
      label={label} id={id} error={error}
      type={show ? "text" : "password"}
      suffix={
        <button type="button" onClick={() => setShow(!show)}
          style={{ color: "var(--ink-3)", fontSize: 13, fontWeight: 500,
            cursor: "pointer", userSelect: "none" }}>
          {show ? "Ocultar" : "Mostrar"}
        </button>
      }
      {...props}
    />
  );
}

// Textarea
function Textarea({ label, id, error, helper, rows = 4, ...props }) {
  const [focused, setFocused] = useState(false);
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
      {label && <label htmlFor={id} style={{ fontSize: 13, fontWeight: 500, color: "var(--ink-2)" }}>{label}</label>}
      <textarea
        id={id} rows={rows}
        onFocus={() => setFocused(true)}
        onBlur={() => setFocused(false)}
        style={{
          width: "100%", padding: "14px 16px",
          background: focused ? "var(--bg-elevated)" : "var(--surface)",
          border: `1.5px solid ${error ? "var(--warm-red)" : focused ? "var(--brand)" : "transparent"}`,
          borderRadius: "var(--r-md)", fontSize: 15,
          outline: "none", resize: "vertical",
          boxShadow: focused ? "0 0 0 4px rgba(255,122,0,0.12)" : "none",
          transition: "all 180ms",
          fontFamily: "var(--ff-b)", color: "var(--ink-1)",
          lineHeight: 1.5,
        }}
        {...props}
      />
      {(error || helper) && <span style={{ fontSize: 12.5, color: error ? "var(--warm-red)" : "var(--ink-3)" }}>{error || helper}</span>}
    </div>
  );
}

// Select dropdown
function Select({ label, id, error, options = [], placeholder, ...props }) {
  const [focused, setFocused] = useState(false);
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 6 }}>
      {label && <label htmlFor={id} style={{ fontSize: 13, fontWeight: 500, color: "var(--ink-2)" }}>{label}</label>}
      <div style={{ position: "relative" }}>
        <select id={id}
          onFocus={() => setFocused(true)} onBlur={() => setFocused(false)}
          style={{
            width: "100%", height: 48, padding: "0 40px 0 16px",
            background: focused ? "var(--bg-elevated)" : "var(--surface)",
            border: `1.5px solid ${error ? "var(--warm-red)" : focused ? "var(--brand)" : "transparent"}`,
            borderRadius: "var(--r-sm)", fontSize: 15, color: "var(--ink-1)",
            outline: "none", appearance: "none",
            boxShadow: focused ? "0 0 0 4px rgba(255,122,0,0.12)" : "none",
            transition: "all 180ms", fontFamily: "var(--ff-b)", cursor: "pointer",
          }}
          {...props}>
          {placeholder && <option value="" disabled>{placeholder}</option>}
          {options.map(o => <option key={o.value} value={o.value}>{o.label}</option>)}
        </select>
        <span style={{ position: "absolute", right: 14, top: "50%", transform: "translateY(-50%)",
          pointerEvents: "none", color: "var(--ink-3)", fontSize: 12 }}>▼</span>
      </div>
      {error && <span style={{ fontSize: 12.5, color: "var(--warm-red)" }}>{error}</span>}
    </div>
  );
}
```

---

## Form Validation

### Validation helpers
```js
const validators = {
  required: (v) => v?.trim() ? null : "Este campo es obligatorio",
  email: (v) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? null : "Email inválido",
  phone: (v) => /^[\d\s\+\-\(\)]{8,}$/.test(v) ? null : "Teléfono inválido",
  minLen: (n) => (v) => v?.length >= n ? null : `Mínimo ${n} caracteres`,
  password: (v) => v?.length >= 8 ? null : "La contraseña debe tener al menos 8 caracteres",
  zip: (v) => /^\d{4}$/.test(v) ? null : "Código postal inválido (4 dígitos)",
};

// useForm hook
function useForm(initialValues, validationRules) {
  const [values, setValues] = useState(initialValues);
  const [errors, setErrors] = useState({});
  const [touched, setTouched] = useState({});
  const [submitting, setSubmitting] = useState(false);

  const set = (field) => (e) => {
    const val = e.target?.value ?? e;
    setValues(v => ({ ...v, [field]: val }));
    if (touched[field] && validationRules[field]) {
      const err = validationRules[field](val);
      setErrors(er => ({ ...er, [field]: err }));
    }
  };

  const touch = (field) => () => {
    setTouched(t => ({ ...t, [field]: true }));
    if (validationRules[field]) {
      const err = validationRules[field](values[field]);
      setErrors(er => ({ ...er, [field]: err }));
    }
  };

  const validate = () => {
    const newErrors = {};
    Object.keys(validationRules).forEach(field => {
      const err = validationRules[field](values[field]);
      if (err) newErrors[field] = err;
    });
    setErrors(newErrors);
    setTouched(Object.keys(validationRules).reduce((a, k) => ({ ...a, [k]: true }), {}));
    return Object.keys(newErrors).length === 0;
  };

  return { values, errors, touched, submitting, setSubmitting, set, touch, validate };
}
```

### Usage example
```jsx
const form = useForm(
  { email: "", password: "" },
  { email: validators.email, password: validators.password }
);

<Input
  label="Email"
  value={form.values.email}
  onChange={form.set("email")}
  onBlur={form.touch("email")}
  error={form.touched.email && form.errors.email}
  type="email"
  placeholder="tu@email.com"
/>
```

---

## Cart State Management

### useCart hook (in-memory, session-scoped)
```jsx
function useCart() {
  const [items, setItems] = useState([]);

  const add = (product, qty = 1) => {
    setItems(prev => {
      const existing = prev.find(i => i.id === product.id);
      if (existing) return prev.map(i => i.id === product.id ? { ...i, qty: i.qty + qty } : i);
      return [...prev, { ...product, qty }];
    });
  };

  const remove = (productId) => setItems(prev => prev.filter(i => i.id !== productId));

  const setQty = (productId, qty) => {
    if (qty <= 0) return remove(productId);
    setItems(prev => prev.map(i => i.id === productId ? { ...i, qty } : i));
  };

  const clear = () => setItems([]);

  const total    = items.reduce((s, i) => s + i.price * i.qty, 0);
  const count    = items.reduce((s, i) => s + i.qty, 0);
  const subtotal = total;
  const delivery = items.length ? 450 : 0;
  const grandTotal = subtotal + delivery;

  return { items, add, remove, setQty, clear, total, count, subtotal, delivery, grandTotal };
}

// Usage at app root
function App() {
  const cart = useCart();
  return (
    <div>
      <Navbar cartCount={cart.count} />
      <ProductGrid onAdd={cart.add} />
      <CartDrawer items={cart.items} setQty={cart.setQty} total={cart.grandTotal} />
    </div>
  );
}
```

### Free shipping progress bar
```jsx
function ShippingBar({ subtotal, threshold = 5000 }) {
  const pct = Math.min(100, (subtotal / threshold) * 100);
  const remaining = Math.max(0, threshold - subtotal);
  return (
    <div style={{ padding: "12px 16px", background: "var(--brand-soft)", borderRadius: "var(--r-sm)" }}>
      <div style={{ fontSize: 12.5, color: "var(--brand-ink)", marginBottom: 8, fontWeight: 500 }}>
        {remaining > 0
          ? <>Te faltan <strong>${remaining.toLocaleString("es-AR")}</strong> para envío gratis 🚀</>
          : <>¡Envío gratis desbloqueado! 🎉</>}
      </div>
      <div style={{ height: 4, background: "rgba(45,24,4,0.12)", borderRadius: 999, overflow: "hidden" }}>
        <div style={{ height: "100%", width: `${pct}%`, background: "var(--brand)",
          borderRadius: 999, transition: "width 400ms var(--ease)" }}/>
      </div>
    </div>
  );
}
```

---

## Auth Flow

### Login Modal
```jsx
function LoginModal({ open, onClose, onSuccess, onSwitchToRegister }) {
  const form = useForm(
    { email: "", password: "" },
    { email: validators.email, password: validators.required }
  );
  const [loading, setLoading] = useState(false);
  const [apiError, setApiError] = useState(null);

  const handleSubmit = async () => {
    if (!form.validate()) return;
    setLoading(true); setApiError(null);
    try {
      // Replace with real auth call
      await new Promise(r => setTimeout(r, 1000));
      onSuccess?.({ email: form.values.email, name: "Usuario" });
      onClose();
    } catch (e) {
      setApiError("Email o contraseña incorrectos.");
    } finally {
      setLoading(false);
    }
  };

  if (!open) return null;
  return (
    <div style={{ position: "fixed", inset: 0, zIndex: 200, display: "flex",
      alignItems: "center", justifyContent: "center", padding: 16 }}>
      <div onClick={onClose} style={{ position: "absolute", inset: 0,
        background: "rgba(20,16,12,0.4)", backdropFilter: "blur(6px)" }}/>
      <div style={{ position: "relative", background: "var(--bg-elevated)", borderRadius: 28,
        padding: 36, width: "min(420px,100%)", boxShadow: "var(--sh-float)",
        animation: "float-up .35s var(--spring)" }}>

        {/* Logo */}
        <div style={{ textAlign: "center", marginBottom: 28 }}>
          <div style={{ width: 48, height: 48, borderRadius: 16, background: "linear-gradient(135deg,#FF9933,#FF7A00)",
            display: "inline-flex", alignItems: "center", justifyContent: "center",
            boxShadow: "0 8px 20px rgba(255,122,0,.35)", marginBottom: 14 }}>
            <span style={{ width: 10, height: 10, borderRadius: 999, background: "white" }}/>
          </div>
          <h2 className="t-d" style={{ margin: 0, fontSize: 26 }}>Bienvenido de vuelta</h2>
          <p style={{ margin: "8px 0 0", fontSize: 14, color: "var(--ink-3)" }}>Ingresá a tu cuenta de FoodStore</p>
        </div>

        {/* Social */}
        <button style={{ width: "100%", height: 48, borderRadius: "var(--r-pill)",
          background: "var(--surface)", border: "1px solid var(--line)", fontSize: 14,
          fontWeight: 500, display: "flex", alignItems: "center", justifyContent: "center",
          gap: 10, marginBottom: 20, cursor: "pointer", transition: "all 180ms" }}
          onMouseEnter={e => e.currentTarget.style.background = "var(--bg-elevated)"}
          onMouseLeave={e => e.currentTarget.style.background = "var(--surface)"}>
          <svg width="18" height="18" viewBox="0 0 24 24"><path d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" fill="#4285F4"/><path d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" fill="#34A853"/><path d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" fill="#FBBC05"/><path d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" fill="#EA4335"/></svg>
          Continuar con Google
        </button>

        <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 20 }}>
          <div style={{ flex: 1, height: 1, background: "var(--line)" }}/>
          <span style={{ fontSize: 12, color: "var(--ink-4)", fontFamily: "var(--ff-m)" }}>O</span>
          <div style={{ flex: 1, height: 1, background: "var(--line)" }}/>
        </div>

        {/* Fields */}
        <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
          <Input label="Email" id="login-email" type="email" placeholder="tu@email.com"
            value={form.values.email} onChange={form.set("email")} onBlur={form.touch("email")}
            error={form.touched.email && form.errors.email}/>
          <PasswordInput label="Contraseña" id="login-password"
            value={form.values.password} onChange={form.set("password")} onBlur={form.touch("password")}
            error={form.touched.password && form.errors.password}
            placeholder="Tu contraseña"/>
        </div>

        <div style={{ display: "flex", justifyContent: "flex-end", marginTop: 8 }}>
          <button style={{ fontSize: 13, color: "var(--brand)", fontWeight: 500, cursor: "pointer" }}>
            ¿Olvidaste tu contraseña?
          </button>
        </div>

        {apiError && (
          <div style={{ marginTop: 12, padding: "10px 14px", background: "rgba(230,57,70,0.08)",
            borderRadius: "var(--r-sm)", fontSize: 13, color: "var(--warm-red)", border: "1px solid rgba(230,57,70,0.15)" }}>
            {apiError}
          </div>
        )}

        <button onClick={handleSubmit} disabled={loading}
          className="btn btn-primary btn-lg"
          style={{ width: "100%", marginTop: 20, opacity: loading ? 0.7 : 1 }}>
          {loading ? <Spinner size={18} color="white"/> : "Ingresar"}
        </button>

        <p style={{ textAlign: "center", fontSize: 13, color: "var(--ink-3)", marginTop: 18 }}>
          ¿No tenés cuenta?{" "}
          <button onClick={onSwitchToRegister} style={{ color: "var(--brand)", fontWeight: 600, cursor: "pointer" }}>
            Registrate gratis
          </button>
        </p>
      </div>
    </div>
  );
}
```

### Register Modal
```jsx
function RegisterModal({ open, onClose, onSuccess, onSwitchToLogin }) {
  const form = useForm(
    { name: "", email: "", password: "", confirm: "" },
    {
      name:     validators.required,
      email:    validators.email,
      password: validators.password,
      confirm:  (v, all) => v === form?.values?.password ? null : "Las contraseñas no coinciden",
    }
  );
  // Same structure as LoginModal — fields, submit, feedback
  // ...
}
```

---

## Address Form

```jsx
const MENDOZA_DEPTS = [
  "Capital","Godoy Cruz","Guaymallén","Las Heras","Luján de Cuyo",
  "Maipú","Lavalle","San Martín","Rivadavia","San Rafael","General Alvear",
];

function AddressForm({ onSave }) {
  const form = useForm(
    { street: "", number: "", floor: "", city: "", zip: "", notes: "" },
    {
      street: validators.required,
      number: validators.required,
      city:   validators.required,
      zip:    validators.zip,
    }
  );
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 16 }}>
      <div style={{ display: "grid", gridTemplateColumns: "1fr auto", gap: 12 }}>
        <Input label="Calle" id="street" placeholder="Ej: Av. San Martín"
          value={form.values.street} onChange={form.set("street")} onBlur={form.touch("street")}
          error={form.touched.street && form.errors.street}/>
        <Input label="Número" id="number" placeholder="1234" style={{ width: 100 }}
          value={form.values.number} onChange={form.set("number")} onBlur={form.touch("number")}
          error={form.touched.number && form.errors.number}/>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
        <Input label="Piso / Depto" id="floor" placeholder="Ej: 3° B (opcional)"
          value={form.values.floor} onChange={form.set("floor")}/>
        <Input label="Código Postal" id="zip" placeholder="5500"
          value={form.values.zip} onChange={form.set("zip")} onBlur={form.touch("zip")}
          error={form.touched.zip && form.errors.zip}/>
      </div>
      <Select label="Departamento" id="city" placeholder="Seleccioná tu departamento"
        options={MENDOZA_DEPTS.map(d => ({ value: d, label: d }))}
        value={form.values.city} onChange={form.set("city")} onBlur={form.touch("city")}
        error={form.touched.city && form.errors.city}/>
      <Textarea label="Indicaciones para el delivery (opcional)" id="notes" rows={3}
        placeholder="Ej: Portero automático, timbre 4B, dejar en conserjería..."
        value={form.values.notes} onChange={form.set("notes")}/>
      <button className="btn btn-primary" style={{ alignSelf: "flex-end" }}
        onClick={() => { if (form.validate()) onSave(form.values); }}>
        Guardar dirección
      </button>
    </div>
  );
}
```

---

## Payment Form

```jsx
const PAYMENT_METHODS = [
  { id: "mercadopago", label: "MercadoPago", icon: "💳", desc: "Tarjeta, cuotas, dinero en cuenta" },
  { id: "card",        label: "Tarjeta",     icon: "💳", desc: "Visa, Mastercard, Amex" },
  { id: "cash",        label: "Efectivo",    icon: "💵", desc: "Pagás al recibir el pedido" },
  { id: "transfer",    label: "Transferencia",icon: "🏦", desc: "CVU / CBU (Banco mendocino)" },
];

function PaymentSelector({ value, onChange }) {
  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
      {PAYMENT_METHODS.map(m => {
        const active = value === m.id;
        return (
          <button key={m.id} onClick={() => onChange(m.id)} style={{
            display: "flex", alignItems: "center", gap: 14, padding: "14px 16px",
            borderRadius: "var(--r-md)", border: `1.5px solid ${active ? "var(--brand)" : "var(--line)"}`,
            background: active ? "var(--brand-soft)" : "var(--bg-elevated)",
            cursor: "pointer", transition: "all 180ms", textAlign: "left",
            boxShadow: active ? "0 0 0 4px rgba(255,122,0,0.08)" : "none",
          }}>
            <span style={{ fontSize: 22 }}>{m.icon}</span>
            <div style={{ flex: 1 }}>
              <div style={{ fontWeight: 600, fontSize: 14, color: active ? "var(--brand-ink)" : "var(--ink-1)" }}>{m.label}</div>
              <div style={{ fontSize: 12, color: active ? "#5A3A1A" : "var(--ink-3)", marginTop: 2 }}>{m.desc}</div>
            </div>
            <div style={{ width: 20, height: 20, borderRadius: 999,
              border: `2px solid ${active ? "var(--brand)" : "var(--ink-4)"}`,
              background: active ? "var(--brand)" : "transparent",
              display: "flex", alignItems: "center", justifyContent: "center" }}>
              {active && <span style={{ width: 8, height: 8, borderRadius: 999, background: "white" }}/>}
            </div>
          </button>
        );
      })}
    </div>
  );
}

// Card input fields (visual only — integrate with real payment gateway)
function CardForm() {
  const form = useForm(
    { number: "", name: "", expiry: "", cvv: "" },
    {
      number: (v) => v?.replace(/\s/g,"").length === 16 ? null : "Número inválido",
      name:   validators.required,
      expiry: (v) => /^\d{2}\/\d{2}$/.test(v) ? null : "Formato MM/AA",
      cvv:    (v) => /^\d{3,4}$/.test(v) ? null : "CVV inválido",
    }
  );

  // Auto-format card number
  const handleCardNumber = (e) => {
    const raw = e.target.value.replace(/\D/g,"").slice(0,16);
    const formatted = raw.match(/.{1,4}/g)?.join(" ") || raw;
    form.set("number")({ target: { value: formatted } });
  };

  // Auto-format expiry
  const handleExpiry = (e) => {
    const raw = e.target.value.replace(/\D/g,"").slice(0,4);
    const formatted = raw.length > 2 ? `${raw.slice(0,2)}/${raw.slice(2)}` : raw;
    form.set("expiry")({ target: { value: formatted } });
  };

  return (
    <div style={{ display: "flex", flexDirection: "column", gap: 14 }}>
      <Input label="Número de tarjeta" id="card-number" placeholder="0000 0000 0000 0000"
        value={form.values.number} onChange={handleCardNumber} onBlur={form.touch("number")}
        error={form.touched.number && form.errors.number} maxLength={19}/>
      <Input label="Nombre en la tarjeta" id="card-name" placeholder="Como aparece en la tarjeta"
        value={form.values.name} onChange={form.set("name")} onBlur={form.touch("name")}
        error={form.touched.name && form.errors.name}/>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12 }}>
        <Input label="Vencimiento" id="card-expiry" placeholder="MM/AA"
          value={form.values.expiry} onChange={handleExpiry} onBlur={form.touch("expiry")}
          error={form.touched.expiry && form.errors.expiry} maxLength={5}/>
        <Input label="CVV" id="card-cvv" placeholder="123" type="password"
          value={form.values.cvv} onChange={form.set("cvv")} onBlur={form.touch("cvv")}
          error={form.touched.cvv && form.errors.cvv} maxLength={4}/>
      </div>
    </div>
  );
}

// Tip selector
function TipSelector({ value, onChange, orderTotal }) {
  const opts = [
    { pct: 0,  label: "Sin propina" },
    { pct: 10, label: "10%" },
    { pct: 15, label: "15%" },
    { pct: 20, label: "20%" },
  ];
  return (
    <div>
      <div style={{ fontSize: 13, fontWeight: 500, color: "var(--ink-2)", marginBottom: 10 }}>
        ¿Querés dejar propina a los chefs?
      </div>
      <div style={{ display: "flex", gap: 8 }}>
        {opts.map(o => {
          const active = value === o.pct;
          const amount = Math.round(orderTotal * o.pct / 100);
          return (
            <button key={o.pct} onClick={() => onChange(o.pct)} style={{
              flex: 1, height: 52, borderRadius: "var(--r-md)",
              border: `1.5px solid ${active ? "var(--brand)" : "var(--line)"}`,
              background: active ? "var(--brand-soft)" : "var(--bg-elevated)",
              color: active ? "var(--brand-ink)" : "var(--ink-2)",
              fontSize: 12, fontWeight: 600, cursor: "pointer", transition: "all 180ms",
              display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", gap: 2,
            }}>
              <span>{o.label}</span>
              {o.pct > 0 && <span style={{ fontSize: 11, opacity: 0.7 }} className="num">${amount.toLocaleString("es-AR")}</span>}
            </button>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Search Input

```jsx
function SearchInput({ onResults, products }) {
  const [query, setQuery] = useState("");
  const [focused, setFocused] = useState(false);
  const debounceRef = useRef(null);

  const handleChange = (e) => {
    const q = e.target.value;
    setQuery(q);
    clearTimeout(debounceRef.current);
    debounceRef.current = setTimeout(() => {
      if (!q.trim()) { onResults([]); return; }
      const results = products.filter(p =>
        p.name.toLowerCase().includes(q.toLowerCase()) ||
        p.chef.toLowerCase().includes(q.toLowerCase()) ||
        p.cat.toLowerCase().includes(q.toLowerCase())
      );
      onResults(results);
    }, 220);
  };

  return (
    <div style={{ position: "relative" }}>
      <span style={{ position: "absolute", left: 14, top: "50%", transform: "translateY(-50%)",
        color: focused ? "var(--brand)" : "var(--ink-3)", transition: "color 180ms", pointerEvents: "none" }}>
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
      </span>
      <input
        value={query} onChange={handleChange}
        onFocus={() => setFocused(true)} onBlur={() => setFocused(false)}
        placeholder="Buscar platos, chefs, categorías…"
        style={{
          width: "100%", height: 48, padding: "0 44px",
          background: focused ? "var(--bg-elevated)" : "var(--surface)",
          border: `1.5px solid ${focused ? "var(--brand)" : "transparent"}`,
          borderRadius: "var(--r-pill)", fontSize: 15, outline: "none",
          boxShadow: focused ? "0 0 0 4px rgba(255,122,0,0.12)" : "none",
          transition: "all 180ms",
        }}
      />
      {query && (
        <button onClick={() => { setQuery(""); onResults([]); }}
          style={{ position: "absolute", right: 14, top: "50%", transform: "translateY(-50%)",
            width: 24, height: 24, borderRadius: 999, background: "var(--surface)",
            display: "flex", alignItems: "center", justifyContent: "center", fontSize: 14 }}>✕</button>
      )}
    </div>
  );
}
```

---

## Toast Notifications

```jsx
function useToasts() {
  const [toasts, setToasts] = useState([]);
  const add = (message, kind = "success") => {
    const id = Date.now();
    setToasts(t => [...t, { id, message, kind }]);
    setTimeout(() => setToasts(t => t.filter(x => x.id !== id)), 3500);
  };
  return { toasts, success: (m) => add(m, "success"), error: (m) => add(m, "error"), info: (m) => add(m, "info") };
}

function ToastStack({ toasts }) {
  const colors = {
    success: { bg: "rgba(94,138,58,0.92)", icon: "✓" },
    error:   { bg: "rgba(230,57,70,0.92)", icon: "✕" },
    info:    { bg: "rgba(20,16,12,0.88)",  icon: "·" },
  };
  return (
    <div style={{ position: "fixed", bottom: 24, left: "50%", transform: "translateX(-50%)",
      zIndex: 999, display: "flex", flexDirection: "column", gap: 8, alignItems: "center" }}>
      {toasts.map(t => (
        <div key={t.id} style={{
          display: "flex", alignItems: "center", gap: 10,
          padding: "12px 20px", borderRadius: "var(--r-pill)",
          background: colors[t.kind].bg,
          backdropFilter: "blur(20px)", color: "white",
          fontSize: 14, fontWeight: 500, boxShadow: "0 8px 28px rgba(20,16,12,0.2)",
          animation: "float-up .3s var(--spring)",
          whiteSpace: "nowrap",
        }}>
          <span>{colors[t.kind].icon}</span>
          {t.message}
        </div>
      ))}
    </div>
  );
}
```

---

## Loading States

```jsx
// Button loading state
function LoadingButton({ loading, children, ...props }) {
  return (
    <button {...props} disabled={loading} style={{ ...props.style, opacity: loading ? 0.75 : 1 }}>
      {loading ? <Spinner size={18} color="white"/> : children}
    </button>
  );
}

// Inline spinner
function Spinner({ size = 20, color = "var(--brand)" }) {
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill="none"
      style={{ animation: "spin 0.8s linear infinite" }}>
      <style>{`@keyframes spin { to { transform: rotate(360deg) } }`}</style>
      <circle cx="12" cy="12" r="9" stroke={color} strokeWidth="2.5" strokeLinecap="round"
        strokeDasharray="50" strokeDashoffset="12"/>
    </svg>
  );
}

// Skeleton card (for ProductGrid loading state)
function SkeletonCard() {
  return (
    <div style={{ background: "var(--bg-elevated)", borderRadius: 24, padding: 14,
      boxShadow: "var(--sh-sm)" }}>
      <div style={{ width: "100%", aspectRatio: "4/3", borderRadius: 18,
        background: "linear-gradient(90deg, var(--surface) 25%, var(--surface-warm) 50%, var(--surface) 75%)",
        backgroundSize: "200% 100%",
        animation: "shimmer 1.4s ease-in-out infinite" }}/>
      <style>{`@keyframes shimmer { from{background-position:200% 0} to{background-position:-200% 0} }`}</style>
      {[80, 55, 100, 70].map((w, i) => (
        <div key={i} style={{ height: i === 0 ? 14 : 12, width: `${w}%`,
          background: "var(--surface)", borderRadius: 6, marginTop: i === 0 ? 14 : 8 }}/>
      ))}
    </div>
  );
}
```

---

## Empty States

```jsx
const EMPTY_STATES = {
  cart: {
    emoji: "🛒", title: "Tu carrito está vacío",
    sub: "Agregá algo delicioso para comenzar",
    cta: "Ver el menú",
  },
  search: {
    emoji: "🔍", title: "Sin resultados",
    sub: "Probá con otro término o explorá el menú completo",
    cta: "Ver todo",
  },
  orders: {
    emoji: "📦", title: "Todavía no tenés pedidos",
    sub: "Tu historial de pedidos aparecerá acá",
    cta: "Hacer mi primer pedido",
  },
  favorites: {
    emoji: "♡", title: "Sin favoritos",
    sub: "Marcá platos con el corazón para guardarlos acá",
    cta: "Explorar menú",
  },
};

function EmptyState({ type = "cart", onCta }) {
  const s = EMPTY_STATES[type];
  return (
    <div style={{ textAlign: "center", padding: "56px 24px", animation: "float-up .4s var(--ease)" }}>
      <div style={{ fontSize: 52, marginBottom: 16, lineHeight: 1 }}>{s.emoji}</div>
      <h3 style={{ margin: "0 0 8px", fontSize: 19, fontWeight: 600, letterSpacing: "-.01em" }}>{s.title}</h3>
      <p style={{ margin: "0 0 24px", fontSize: 14, color: "var(--ink-3)", maxWidth: 280, marginInline: "auto", lineHeight: 1.5 }}>{s.sub}</p>
      {onCta && <button className="btn btn-primary" onClick={onCta}>{s.cta}</button>}
    </div>
  );
}
```

---

## Global App State Pattern

```jsx
// appState.js — scaffold for larger apps
const initialState = {
  user:   null,          // { id, name, email, avatar }
  cart:   [],            // [{ ...product, qty }]
  orders: [],            // past orders
  ui: {
    cartOpen:   false,
    loginOpen:  false,
    searchOpen: false,
    screen:     "home",  // "home" | "menu" | "checkout" | "orders"
  },
};

function appReducer(state, action) {
  switch (action.type) {
    case "LOGIN":           return { ...state, user: action.payload, ui: { ...state.ui, loginOpen: false } };
    case "LOGOUT":          return { ...state, user: null, cart: [] };
    case "CART_ADD": {
      const existing = state.cart.find(i => i.id === action.payload.id);
      return { ...state, cart: existing
        ? state.cart.map(i => i.id === action.payload.id ? { ...i, qty: i.qty + 1 } : i)
        : [...state.cart, { ...action.payload, qty: 1 }] };
    }
    case "CART_REMOVE":     return { ...state, cart: state.cart.filter(i => i.id !== action.payload) };
    case "CART_SET_QTY":    return { ...state, cart: state.cart.map(i => i.id === action.payload.id ? { ...i, qty: action.payload.qty } : i).filter(i => i.qty > 0) };
    case "CART_CLEAR":      return { ...state, cart: [] };
    case "UI_SET":          return { ...state, ui: { ...state.ui, ...action.payload } };
    case "SCREEN":          return { ...state, ui: { ...state.ui, screen: action.payload } };
    default:                return state;
  }
}

// Usage
function App() {
  const [state, dispatch] = useReducer(appReducer, initialState);
  const go       = (screen)  => dispatch({ type: "SCREEN", payload: screen });
  const addCart  = (product) => dispatch({ type: "CART_ADD", payload: product });
  const openCart = ()        => dispatch({ type: "UI_SET", payload: { cartOpen: true } });
  const openLogin = ()       => dispatch({ type: "UI_SET", payload: { loginOpen: true } });
  const login    = (user)    => dispatch({ type: "LOGIN", payload: user });
  // ...
}
```
