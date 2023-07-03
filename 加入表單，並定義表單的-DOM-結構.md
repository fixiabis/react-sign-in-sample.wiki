我們將表單設計成一個元件，並在 App 中使用：

```tsx
import { SignInForm } from "./components/sign-in-form";

function App() {
  return (
    <div className="sign-in-page">
      <SignInForm />
    </div>
  );
}
```

建立表單元件：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form"></form>;
  );
}
```