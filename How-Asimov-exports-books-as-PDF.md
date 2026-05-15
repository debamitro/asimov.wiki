## Book_project.json

Asimov relies on a file called book_project.json which specifies the order of chapters constituting the book.
An example is

```json
{
  "order": [
    "Cover.md",
    "Introduction.md",
    "chapters/chap_01.md",
    "chapters/chap_02.md",
    "chapters/chap_03.md",
    "Back cover.md"
  ]
}
```

## Converting to HTML

Asimov uses the marked markdown parser bundled with VS Code to convert the markdown files into a single HTML file representing the book.
The code for this part is present in [src/vs/workbench/contrib/asimov/browser/exportBook.ts](https://github.com/debamitro/asimov/src/vs/workbench/contrib/asimov/browser/exportBook.ts)

## Exporting as PDF

This happens from the electron-main process inside VS Code. Asimov starts a nodejs HTTP server serving the HTML file representing the book. Then, playwright is used to open a headless Chromium browser to access the page and print it out as a PDF file.

The code for this part is present in [src/vs/workbench/contrib/asimov/electron-main/bookPrinterService.ts](https://github.com/debamitro/asimov/src/vs/workbench/contrib/asimov/electron-main/bookPrinterService.ts)
```typescript
				const { chromium } = (await import('playwright'));
				if (!chromium) {
					throw new Error("chromium could not be loaded");
				}

				const browser = await chromium.launch();
				const page = await browser.newPage();

				// Load the page from the local server
				await page.goto(baseUrl, { waitUntil: 'networkidle' });

				// Wait for any dynamic content (e.g., Paged.js) to finish processing
				await page.waitForTimeout(2000);

				const pdfBuffer = await page.pdf({
					format: 'A4',
					printBackground: true,
					margin: {
						top: '1cm',
						right: '1cm',
						bottom: '1cm',
						left: '1cm'
					}
				});

				// Close browser
				await browser.close();

				// Save PDF using file service
				const pdfUri = URI.file(pdfPath);
				await this.fileService.writeFile(pdfUri, VSBuffer.wrap(pdfBuffer));
```

Note the dynamic import of playwright. This is done to avoid increasing the size of the Asimov installation. However, this imposes a runtime dependency on the particular playwright version. Which practically means that the path where playwright executables are kept needs to have the same Chromium executable as the one Asimov was built against. On MacOS, the path is

```
$HOME/Library/Caches/ms-playwright/chromium-<version-number>
```

Ideally this version dependency should go away.