Welcome to the FiveM-CoraUI wiki! 😎

This library is for FiveM only, it can be used in [Lua](https://github.com/hoyame/FiveM-CoraUI/releases/tag/v.1.0.0), [JavaScript](https://github.com/hoyame/FiveM-CoraUI/releases) or [TypeScript](https://github.com/hoyame/FiveM-CoraUI/releases)


<details>
  <summary>Installation for JavaScript / TypeScript</summary>

**Here are the instructions to download and prepare the menu on windows !**

(step by step)
```sh
git clone https://github.com/hoyame/FiveM-CoraUI

cd FiveM-CoraUI

npm install

npm run dev
```



</details>

<details>
  <summary>JavaScript / TypeScript Developement</summary>

If you are developing in JavaScript or TypeScript, this menu library can make your life easier !

Here are some examples : 

* **To create a Menu** : 
To create a menu you first need to export _CoraUI_ in your JavaScript/TypeScript file.

```ts
import { CoraUI } from "./index"
```

Then you need to actually create it !

Here is a blank menu :
```ts
CoraUI.openMenu({
  name: 'Menu Title',
  subtitle: "Menu Subtitle",
  glare: true,
  buttons: [
  ],
  submenus: {
  }
})
```

if everything went well, you should have this [result](https://prnt.sc/149nqrq)

* **To create a Button** : 
In the [buttons](https://prnt.sc/149knio) array

Images : A [simple button](https://prnt.sc/149lh93) and [a "full" button](https://prnt.sc/164734m)
```ts
// Simple button :
{ name: 'Simple button', onClick: () => console.log("Simple Button !")},

// A "Full" Button
{ name: 'Button', description: "My description !", rightText: "Hey !", backgroundColor: [255, 0, 0], onClick: () => {
     console.log("Hey")
}},

```

</details>
