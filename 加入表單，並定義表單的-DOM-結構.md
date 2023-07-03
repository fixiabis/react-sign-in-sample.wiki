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
import "./sign-in-form.scss";

export function SignInForm() {
  return (
    <form className="sign-in-form"></form>;
  );
}
```

現在，我們要參考顯示，決定畫面中會有什麼樣的元素：

<img width="655" alt="image" src="https://github.com/fixiabis/react-sign-in-sample/assets/22314182/49999815-0b30-4aa6-b3e1-4323cf4edfc6">

有標題，字樣為 "Wellcome Back"：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
    </form>;
  );
}
```

有三個社群平台按鈕：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
    </form>
  );
}
```

有電子信箱輸入框和密碼輸入框：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
      <input className="sign-in-form--input -email" type="email" placeholder="Email" />
      <input className="sign-in-form--input -password" type="password" placeholder="Password" />
    </form>
  );
}
```

噢，密碼輸入框中有額外的一個顯示開關，但是 `input` 是沒辦法放入其他元素的。
因此，我們要在外面用一個容器，將 `input` 包起來，並加上一個開關：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
      <input className="sign-in-form--input -email" type="email" placeholder="Email" />
      <div className="sign-in-form--input -password -wrapper">
        <input className="sign-in-form--input -password" type="password" placeholder="Password" />
        <div className="sign-in-form--password-visibility-toggle"></div>
      </div>
    </form>
  );
}
```

> 對於 `.sign-in-form` 來說，他排版時只認識 `.sign-in-form--input`，因此我們的容器應該要保持相同的名稱。

再來是送出按鈕：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
      <input className="sign-in-form--input -email" type="email" placeholder="Email" />
      <div className="sign-in-form--input -password -wrapper">
        <input className="sign-in-form--input -password" type="password" placeholder="Password" />
        <div className="sign-in-form--password-visibility-toggle"></div>
      </div>
      <button className="sign-in-form--button" type="submit">
        Sign In
      </button>
    </form>
  );
}
```

然後是關於建立帳號和忘記密碼的提示文字：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
      <input className="sign-in-form--input -email" type="email" placeholder="Email" />
      <div className="sign-in-form--input -password -wrapper">
        <input className="sign-in-form--input -password" type="password" placeholder="Password" />
        <div className="sign-in-form--password-visibility-toggle"></div>
      </div>
      <button className="sign-in-form--button" type="submit">
        Sign In
      </button>
      <div className="sign-in-form--hints">
        <div className="sign-in-form--hint -create-account">
          New here?{" "}
          <a className="sign-in-form--link" href="#">
            Create account
          </a>
        </div>
        <div className="sign-in-form--hint -forget-password">
          <a className="sign-in-form--link" href="#">
            Forgot your password?
          </a>
        </div>
      </div>
    </form>
  );
}
```

等等，還有其他狀態的顯示：

<img width="682" alt="image" src="https://github.com/fixiabis/react-sign-in-sample/assets/22314182/fe57c8b8-7992-440d-ba27-693e18d13a22">

信箱有錯誤狀態，會有一個彈出式的顯示區塊，按鈕則有 disabled 和 active 之分，這裡我們將 disabled 視為預設的按鈕樣式，考慮 active 的情況：

```tsx
export function SignInForm() {
  return (
    <form className="sign-in-form">
      <div className="sign-in-form--title">Welcome Back</div>
      <div className="sign-in-form--social-buttons">
        <button className="sign-in-form--social-button -facebook" type="button"></button>
        <button className="sign-in-form--social-button -twitter" type="button"></button>
        <button className="sign-in-form--social-button -google" type="button"></button>
      </div>
      <div className="sign-in-form--input -email -wrapper">
        <input className="sign-in-form--input -email" type="email" placeholder="Email" />
        <div className="sign-in-form--input-popover">
          <strong>Email not recognized.</strong>
          <br />
          Do you need to create an account?{" "}
          <a className="sign-in-form--link" href="#">
            Click here
          </a>
        </div>
      </div>
      <div className="sign-in-form--input -password -wrapper">
        <input className="sign-in-form--input -password" type="password" placeholder="Password" />
        <div className="sign-in-form--password-visibility-toggle"></div>
      </div>
      <button className="sign-in-form--button -active" type="submit">
        Sign In
      </button>
      <div className="sign-in-form--hints">
        <div className="sign-in-form--hint -create-account">
          New here?{" "}
          <a className="sign-in-form--link" href="#">
            Create account
          </a>
        </div>
        <div className="sign-in-form--hint -forget-password">
          <a className="sign-in-form--link" href="#">
            Forgot your password?
          </a>
        </div>
      </div>
    </form>
  );
}
```
