# Ethiopian Bank and Wallet Logos

31 logos for Ethiopian banks and mobile wallets, cleanly named and ready for apps, invoices, presentations and design work.

[![Preview of all 31 logos](preview.png)](https://nikodimosn.github.io/ethiopian-bank-logos/)

**[Download all logos (ZIP)](https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/downloads/ethiopian-bank-logos.zip)** | **[Open the live preview](https://nikodimosn.github.io/ethiopian-bank-logos/)**

If these save you time, star the repo so other developers can find it.

## What you get

| Folder or file | Contents |
| --- | --- |
| `logos/banks`, `logos/wallets` | 25 bank and 6 wallet logos as PNG, at original size |
| `icons` | The same 31 logos on a 256 x 256 square, so they line up in lists |
| `logos.json`, `logos.csv` | Name, type, aliases, size, file path and URL for every logo |
| `downloads/ethiopian-bank-logos.zip` | Everything above in one file |

File names are lowercase with dashes: `awash-bank.png`, `commercial-bank-of-ethiopia.png`, `telebirr.png`.

## What you can use them for

- **Putting together a payment screen?** Show Telebirr, CBE Birr and M-Pesa as options people recognise at a glance.
- **Building a bank transfer form?** Put a logo beside every bank in the dropdown.
- **Designing an invoice?** Add your bank's logo next to the account details.
- **Launching an online shop?** Add a row of accepted payment methods to the footer.
- **Making a finance or budgeting app?** Label each linked account with its bank.
- **Preparing a pitch deck or report?** Drop in clean logos without hunting through websites.
- **Printing a "pay here" sign?** Show customers which banks and wallets you take. Check the size first: files range from 160 to 1080 px wide.

## Use them by URL

You don't have to download anything. [jsDelivr](https://www.jsdelivr.com/) serves files from public GitHub repositories free of charge:

```text
https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/icons/{slug}.png
https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/logos/banks/{slug}.png
https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/logos/wallets/{slug}.png
https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/logos.json
```

For a production app, download the files and host them yourself.

### HTML

```html
<img src="https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/icons/telebirr.png"
     width="48" height="48" alt="Telebirr">
```

### JavaScript

```js
const base = "https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/";
const { logos } = await fetch(base + "logos.json").then((r) => r.json());
const wallets = logos.filter((l) => l.type === "wallet");
```

### React

```jsx
const CDN = "https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/icons";

export function BankLogo({ slug, name, size = 48 }) {
  return <img src={`${CDN}/${slug}.png`} width={size} height={size} alt={name} />;
}

// <BankLogo slug="awash-bank" name="Awash Bank" />
```

### Flutter

```dart
Image.network(
  'https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/icons/dashen-bank.png',
  width: 48,
  height: 48,
  semanticLabel: 'Dashen Bank',
)
```

### Laravel Blade

```blade
<img src="https://cdn.jsdelivr.net/gh/nikodimosn/ethiopian-bank-logos@main/icons/{{ $bank->slug }}.png"
     width="48" height="48" alt="{{ $bank->name }}">
```

## All logos

"Logo" is the original-size file. "Icon" is the 256 x 256 square.

### Banks (25)

<table>
<tr><td align="center" width="25%"><a href="logos/banks/abay-bank.png"><img src="icons/abay-bank.png" width="96" height="96" alt="Abay Bank logo"></a><br><b>Abay Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/abay-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/abay-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/addis-international-bank.png"><img src="icons/addis-international-bank.png" width="96" height="96" alt="Addis International Bank logo"></a><br><b>Addis International Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/addis-international-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/addis-international-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/ahadu-bank.png"><img src="icons/ahadu-bank.png" width="96" height="96" alt="Ahadu Bank logo"></a><br><b>Ahadu Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/ahadu-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/ahadu-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/amhara-bank.png"><img src="icons/amhara-bank.png" width="96" height="96" alt="Amhara Bank logo"></a><br><b>Amhara Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/amhara-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/amhara-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/anbesa-international-bank.png"><img src="icons/anbesa-international-bank.png" width="96" height="96" alt="Anbesa International Bank logo"></a><br><b>Anbesa International Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/anbesa-international-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/anbesa-international-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/awash-bank.png"><img src="icons/awash-bank.png" width="96" height="96" alt="Awash Bank logo"></a><br><b>Awash Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/awash-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/awash-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/bank-of-abyssinia.png"><img src="icons/bank-of-abyssinia.png" width="96" height="96" alt="Bank of Abyssinia logo"></a><br><b>Bank of Abyssinia</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/bank-of-abyssinia.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/bank-of-abyssinia.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/berhan-bank.png"><img src="icons/berhan-bank.png" width="96" height="96" alt="Berhan Bank logo"></a><br><b>Berhan Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/berhan-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/berhan-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/bunna-bank.png"><img src="icons/bunna-bank.png" width="96" height="96" alt="Bunna Bank logo"></a><br><b>Bunna Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/bunna-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/bunna-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/commercial-bank-of-ethiopia.png"><img src="icons/commercial-bank-of-ethiopia.png" width="96" height="96" alt="Commercial Bank of Ethiopia logo"></a><br><b>Commercial Bank of Ethiopia</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/commercial-bank-of-ethiopia.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/commercial-bank-of-ethiopia.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/cooperative-bank-of-oromia.png"><img src="icons/cooperative-bank-of-oromia.png" width="96" height="96" alt="Cooperative Bank of Oromia logo"></a><br><b>Cooperative Bank of Oromia</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/cooperative-bank-of-oromia.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/cooperative-bank-of-oromia.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/dashen-bank.png"><img src="icons/dashen-bank.png" width="96" height="96" alt="Dashen Bank logo"></a><br><b>Dashen Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/dashen-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/dashen-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/enat-bank.png"><img src="icons/enat-bank.png" width="96" height="96" alt="Enat Bank logo"></a><br><b>Enat Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/enat-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/enat-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/gadaa-bank.png"><img src="icons/gadaa-bank.png" width="96" height="96" alt="Gadaa Bank logo"></a><br><b>Gadaa Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/gadaa-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/gadaa-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/global-bank-ethiopia.png"><img src="icons/global-bank-ethiopia.png" width="96" height="96" alt="Global Bank Ethiopia logo"></a><br><b>Global Bank Ethiopia</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/global-bank-ethiopia.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/global-bank-ethiopia.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/hibret-bank.png"><img src="icons/hibret-bank.png" width="96" height="96" alt="Hibret Bank logo"></a><br><b>Hibret Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/hibret-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/hibret-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/hijra-bank.png"><img src="icons/hijra-bank.png" width="96" height="96" alt="Hijra Bank logo"></a><br><b>Hijra Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/hijra-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/hijra-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/nib-international-bank.png"><img src="icons/nib-international-bank.png" width="96" height="96" alt="Nib International Bank logo"></a><br><b>Nib International Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/nib-international-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/nib-international-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/oromia-international-bank.png"><img src="icons/oromia-international-bank.png" width="96" height="96" alt="Oromia International Bank logo"></a><br><b>Oromia International Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/oromia-international-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/oromia-international-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/siinqee-bank.png"><img src="icons/siinqee-bank.png" width="96" height="96" alt="Siinqee Bank logo"></a><br><b>Siinqee Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/siinqee-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/siinqee-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/tsedey-bank.png"><img src="icons/tsedey-bank.png" width="96" height="96" alt="Tsedey Bank logo"></a><br><b>Tsedey Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/tsedey-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/tsedey-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/tsehay-bank.png"><img src="icons/tsehay-bank.png" width="96" height="96" alt="Tsehay Bank logo"></a><br><b>Tsehay Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/tsehay-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/tsehay-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/wegagen-bank.png"><img src="icons/wegagen-bank.png" width="96" height="96" alt="Wegagen Bank logo"></a><br><b>Wegagen Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/wegagen-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/wegagen-bank.png">Icon</a></td><td align="center" width="25%"><a href="logos/banks/zamzam-bank.png"><img src="icons/zamzam-bank.png" width="96" height="96" alt="ZamZam Bank logo"></a><br><b>ZamZam Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/zamzam-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/zamzam-bank.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/banks/zemen-bank.png"><img src="icons/zemen-bank.png" width="96" height="96" alt="Zemen Bank logo"></a><br><b>Zemen Bank</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/banks/zemen-bank.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/zemen-bank.png">Icon</a></td></tr>
</table>

### Mobile wallets (6)

<table>
<tr><td align="center" width="25%"><a href="logos/wallets/airtel-money.png"><img src="icons/airtel-money.png" width="96" height="96" alt="Airtel Money logo"></a><br><b>Airtel Money</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/airtel-money.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/airtel-money.png">Icon</a></td><td align="center" width="25%"><a href="logos/wallets/amole.png"><img src="icons/amole.png" width="96" height="96" alt="Amole logo"></a><br><b>Amole</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/amole.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/amole.png">Icon</a></td><td align="center" width="25%"><a href="logos/wallets/cbe-birr.png"><img src="icons/cbe-birr.png" width="96" height="96" alt="CBE Birr logo"></a><br><b>CBE Birr</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/cbe-birr.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/cbe-birr.png">Icon</a></td><td align="center" width="25%"><a href="logos/wallets/kacha.png"><img src="icons/kacha.png" width="96" height="96" alt="Kacha logo"></a><br><b>Kacha</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/kacha.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/kacha.png">Icon</a></td></tr>
<tr><td align="center" width="25%"><a href="logos/wallets/m-pesa.png"><img src="icons/m-pesa.png" width="96" height="96" alt="M-Pesa logo"></a><br><b>M-Pesa</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/m-pesa.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/m-pesa.png">Icon</a></td><td align="center" width="25%"><a href="logos/wallets/telebirr.png"><img src="icons/telebirr.png" width="96" height="96" alt="Telebirr logo"></a><br><b>Telebirr</b><br><a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/logos/wallets/telebirr.png">Logo</a> | <a href="https://github.com/nikodimosn/ethiopian-bank-logos/raw/main/icons/telebirr.png">Icon</a></td></tr>
</table>


## Good to know

- Some logos are transparent and some have a solid background. `logos.json` marks which is which.
- The Abay Bank logo has white parts, so place it on a tinted or dark background.
- Banks do rebrand. If a logo is out of date or missing, [open an issue](https://github.com/nikodimosn/ethiopian-bank-logos/issues) or send a pull request with a PNG of 512 px or larger.

## Sharing and credit

Please link people to this repository rather than re-uploading the files, so they always get the current set:

```text
Ethiopian bank and wallet logos: https://github.com/nikodimosn/ethiopian-bank-logos
```

## Trademarks and license

Every logo is a trademark of its owner. This is an unofficial collection, not affiliated with or endorsed by any bank or wallet. Use a logo to refer to that company's service, follow its brand rules, and don't imply a partnership you don't have.

The website code and data files are under the [MIT License](LICENSE). That license does not cover the logos.

Collected by [Nikodimos Negash](https://github.com/nikodimosn).
