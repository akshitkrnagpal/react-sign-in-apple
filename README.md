# react-sign-in-apple
> React Component for Sign in with Apple

[![NPM](https://img.shields.io/npm/v/react-sign-in-apple.svg)](https://www.npmjs.com/package/react-sign-in-apple) 

## Install

```bash
npm install --save react-sign-in-apple
```

## Usage

```js
import React from 'react'

import { AppleLogin } from 'react-sign-in-apple'

const AppleLoginComponent = () => {
  return (
    <AppleLogin
      clientId="[clientId]"
      redirectURI="[redirectURI]"
      onSuccess={console.log}
      onFailure={console.error}
      render={({ onClick }) => (
        <button onClick={onClick}>Sign in with Apple</button>
      )}
    />
  )
}
```

## Props

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | `string` | Yes | Your Apple Service ID (client identifier), passed to `AppleID.auth.init`. |
| `redirectURI` | `string` | Yes | The redirect URI registered for your Service ID, passed to `AppleID.auth.init`. |
| `scope` | `string` | No | Scopes to request from the user (for example `name email`), passed to `AppleID.auth.init`. |
| `state` | `string` | No | Arbitrary string returned with the authorization response (useful to prevent CSRF attacks), passed to `AppleID.auth.init`. |
| `nonce` | `string` | No | String used to verify the identity token, passed to `AppleID.auth.init`. |
| `usePopup` | `boolean` | No | When `true`, the sign-in is performed in a popup window instead of a full-page redirect. Passed to `AppleID.auth.init`. |
| `responseType` | `string` (`'code'` \| `'id_token'`) | No | Part of the component's `Props` type. Note: currently it is not forwarded to Apple's SDK by the component. |
| `responseMode` | `string` (`'query'` \| `'fragment'` \| `'form_post'`) | No | Part of the component's `Props` type. Note: currently it is not forwarded to Apple's SDK by the component. |
| `onSuccess` | `(authorization) => void` | No | Called with the authorization object returned by `AppleID.auth.signIn()` when sign-in succeeds. |
| `onFailure` | `(error) => void` | No | Called with the error when sign-in fails or is cancelled. |
| `mode` | `string` | No | Passed to the default button as the `data-mode` attribute to control its alignment. |
| `type` | `string` | No | Passed to the default button as the `data-type` attribute to control the button text and icon style. |
| `appearance` | `object` | No | Styling options for the default button. See the table below. Ignored when `render` is provided. |
| `render` | `(props) => JSX.Element` | No | Renders a custom sign-in button instead of the default one. Receives `{ onClick }`; attach `onClick` to your own element. |

### `appearance`

| Property | Type | Description |
| --- | --- | --- |
| `color` | `'black'` \| `'white'` | Sets the `data-color` attribute of the default button. |
| `border` | `boolean` | Sets the `data-border` attribute of the default button. |
| `borderRadius` | `number` | Sets the `data-border-radius` attribute of the default button. |
| `width` | `number` | Sets the `data-width` attribute of the default button. |
| `height` | `number` | Sets the `data-height` attribute of the default button. |

> The component loads Apple's JS SDK script (`appleid.auth.js`) automatically and initializes it with the props passed to `AppleID.auth.init`. Allowed values for the button attributes are documented in [Apple's documentation](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/configuring_your_webpage_for_sign_in_with_apple).

## Additional Info
See [link](https://developer.apple.com/documentation/sign_in_with_apple/sign_in_with_apple_js/configuring_your_webpage_for_sign_in_with_apple) for docs on Sign in with Apple

## License

MIT © [Akshit Kr Nagpal](https://github.com/akshitkrnagpal)
