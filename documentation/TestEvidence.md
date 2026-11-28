# Evidência de teste inicial
Node v22.16.0, comando node --test tests/*.test.js em cópia local de três arquivos verificada por git hash-object contra blobs remotos: SceneState.js c4b6e284aea70fd0c54ededc177642a63021fb96; Sheets.js 3d79a8f571d8c49c2b3529090c45026b793cd588; Domain.test.js 0fc78e0e8a4b79bd9a29ffd09b7e92377afc5a80. Resultado: 4 testes aprovados, 0 falhas (timestamp, histórico utilitário, URL segura, proteção de IDs/fórmulas e conflitos detectáveis). Não prova integração da interface. DNS do ambiente local não resolveu github.com; build completo, navegador e auditoria de dependências aguardam CI. Nenhum deploy autorizado.

## V7.1 baseline and candidate
Baseline 6e73f9401d13c13ebfb61345d6e847943acff95f (V7) was published by workflow 46053779288 following successful Quality Gate 46052633226. Prior browser screenshots are in artifact 15225452447. Candidate copy verification: 130/130 same Git blob SHA and byte length before catalog path update. SHA-256, catalog format, runtime and production build validation are required in the new gate; results not yet asserted.

### V7.1 localization validation
First candidate passed unit tests, build, asset validation, original identity and production asset smoke, and four bilingual viewport tests. The operational locale test was blocked by ambiguous substring matching of Ambiente and Luz ambiente; exact labels are now used (no product-state change). Final run must pass all gates. Public release workflow includes direct HTTP SHA-256 verification for three hero formats and stock GLB, plus Chromium smoke screenshots on the deployed URL.

## V7.2 baseline and evidence
V7.1 main c46e48cfd144893ec1dc83839e18bf117c71628d; full Quality Gate 46073279890 and public deployment 46074719126 succeeded. Screenshot source: public release artifact 15234438332, Stock.png, 1440×900; cropped to (260,360,1000,840), 740×480, unchanged scene pixels in PNG; WebP quality 88. SHA-256 and Git blob hashes in inventory. Before: DesktopEnglish.png and MobileEnglish.png in same artifact. V7.2 test suite captures normal, hovered, expanded, sidebar/profile, flags, mobile and below-fold screenshot; covers pointer return, no prefetch, zoom/pan/fullscreen/download/focus, reduced motion and alternative portrait fixture. Results pending.

V7.2 initial CI 46078792619: all earlier gates and eight of nine Home-specific tests passed. Fullscreen exit/Escape failed because the asynchronous native fullscreen transition could still be active when Escape was pressed. Use actual fullscreen state in the key handler and await confirmed exit in the browser regression; retain dialog-close and focus restoration assertions. Re-run full gate.

V8 viewer candidate: verify actual bounding rect of portrait and landscape image against stage, centering and aspect ratio, reset to 100%, correct PNG and Home regression. Initial baseline ecd04f31a354f8a250485eecd19d709ba79011e1.
