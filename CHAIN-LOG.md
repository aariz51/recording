| ## | skill | what it changed | files touched |
| --- | --- | --- | --- |
| 1 | investigate | Traced the failed install to the unused `electron-icon-builder → icon-gen → svg2png → phantomjs-prebuilt` dependency chain, then traced the second launch failure to npm 11's unapproved Electron install script. | `package.json`, `package-lock.json` |
| 2 | diagnosing-bugs | Used `npm install` and `npm run dev` as the setup feedback loop; removed the obsolete dependency and explicitly approved the install scripts required by the desktop runtime. | `package.json`, `package-lock.json` |
| 3 | tdd | Verified the install/launch boundary: dependencies install, Vite builds, Electron starts, and the Recordia media server listens successfully. No product-code test was appropriate for dependency installation. | `package.json`, `package-lock.json` |
