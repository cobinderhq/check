# Cobinder check

A GitHub Action that sends accessibility results to a product's Automated findings on [Cobinder](https://cobinder.com). Give it the axe-core, Lighthouse or pa11y files your tests already write, so CI doesn't run axe-core a second time. If your team doesn't yet scan for accessibility, it can check a list of pages with axe-core instead.

## Results your tests already wrote

Add a step after your tests:

```yaml
- name: Accessibility tests
  run: npx playwright test
  continue-on-error: true

- uses: cobinder-com/check@v1
  with:
    product: PRODUCT_ID
    results: a11y-results/*.json
    key: ${{ secrets.COBINDER_KEY }}
```

## Check a list of pages

```yaml
- uses: cobinder-com/check@v1
  with:
    product: PRODUCT_ID
    urls: a11y/pages.txt
    key: ${{ secrets.COBINDER_KEY }}
```

`a11y/pages.txt` holds one address per line, up to 200. For pages behind a login, pass a saved Playwright sign-in with `storage-state`.

## Inputs

| Input | Required | What it is |
| --- | --- | --- |
| `product` | Yes | The product id, from **Findings > Automated checks** in the app |
| `key` | Yes | A key that can write, from **Settings > Agents**. Pass it from a secret |
| `results` | One of these | Results files: axe-core, Lighthouse, pa11y or pa11y-ci JSON, as paths, globs or directories |
| `urls` | One of these | A file of page addresses to check with axe-core on the runner |
| `storage-state` | No | A saved Playwright sign-in for pages behind a login, used with `urls` |
| `server` | No | The Cobinder address. Defaults to `https://cobinder.com` |
| `version` | No | The [cobinder](https://www.npmjs.com/package/cobinder) package version. Defaults to `0.2` |

Results are trimmed to rule, WCAG criteria, page, element selector and a short snippet before they're sent, so cookies, screenshots and page bodies stay on the runner.

The full guide is in the [developer docs](https://cobinder.com/developers/github-action).

## License

MIT
