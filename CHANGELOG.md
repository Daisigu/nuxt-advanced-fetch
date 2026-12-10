# Changelog


## v2.1.0

### 🚀 Enhancements

- Add Nuxt 4 compatibility (supports Nuxt >=3.0.0)
- Update @nuxt/module-builder to 1.0.4
- Add typecheck and build jobs to CI workflow
- Add test verifying per-call handlers do not replace global handlers

### 📖 Documentation

- Complete README rewrite with comparison table against native $fetch and createUseFetch
- Document ofetch hook replacement behavior (verified from v1.5.x source)
- Document Nuxt createUseFetch hook replacement behavior (from PR#32300)
- Add realistic auth/refresh-token interceptor example
- Add execution order documentation

### 💅 Refactors

- Update package.json exports for new module-builder requirements
- Improve package.json metadata (description, keywords, repository fields)

### ❤️ Contributors

- Daisigu

## v2.0.0

[compare changes](https://github.com/Daisigu/nuxt-advanced-fetch/compare/v1.1.1...v2.0.0)

### 🚀 Enhancements

- Add name in defineOptions ([505702d](https://github.com/Daisigu/nuxt-advanced-fetch/commit/505702d))
- Add compatibility support for Nuxt 3.12.0 and above ([1fab4b9](https://github.com/Daisigu/nuxt-advanced-fetch/commit/1fab4b9))

### 🩹 Fixes

- Linter ([9548865](https://github.com/Daisigu/nuxt-advanced-fetch/commit/9548865))

### 💅 Refactors

- Update github ci ([4031cc6](https://github.com/Daisigu/nuxt-advanced-fetch/commit/4031cc6))
- Update module description and keywords ([fae4155](https://github.com/Daisigu/nuxt-advanced-fetch/commit/fae4155))
- JSDoc for types, rename types, remeove I/T prefixes ([aeecdca](https://github.com/Daisigu/nuxt-advanced-fetch/commit/aeecdca))
- Add options with order to  handlers, lift utils from setup ([524ddf3](https://github.com/Daisigu/nuxt-advanced-fetch/commit/524ddf3))

### 📖 Documentation

- Update README.md ([03d92a4](https://github.com/Daisigu/nuxt-advanced-fetch/commit/03d92a4))

### 🏡 Chore

- Update module version to match package.json ([bd0dd4b](https://github.com/Daisigu/nuxt-advanced-fetch/commit/bd0dd4b))
- Update keywords ([2d77bcc](https://github.com/Daisigu/nuxt-advanced-fetch/commit/2d77bcc))
- Bump version to 1.1.2 in package.json ([5a36407](https://github.com/Daisigu/nuxt-advanced-fetch/commit/5a36407))

### ✅ Tests

- Add unit tests for $api handler order and options, update fixture components ([165be32](https://github.com/Daisigu/nuxt-advanced-fetch/commit/165be32))

### ❤️ Contributors

- B.gogol <bogd2288@gmail.com>
- Богдан Гоголь <bogd2288@gmail.com>

## v1.1.1

[compare changes](https://github.com/your-org/nuxt-advanced-fetch/compare/v1.1.0...v1.1.1)

### 💅 Refactors

- Add defineNuxtPlugin import ([9f6a37f](https://github.com/your-org/nuxt-advanced-fetch/commit/9f6a37f))
- Playground examples ([c710ce8](https://github.com/your-org/nuxt-advanced-fetch/commit/c710ce8))
- Playground compatibilityDate ([3d27918](https://github.com/your-org/nuxt-advanced-fetch/commit/3d27918))

### ❤️ Contributors

- Богдан Гоголь <bogd2288@gmail.com>

## v1.1.0


### 🚀 Enhancements

- Playground example ([b3a9cec](https://github.com/your-org/nuxt-advanced-fetch/commit/b3a9cec))
- Add license ([cca48a4](https://github.com/your-org/nuxt-advanced-fetch/commit/cca48a4))

### 💅 Refactors

- Improve fetch instance ([e9edb72](https://github.com/your-org/nuxt-advanced-fetch/commit/e9edb72))
- Remove unused dir imports and alias ([4172e3e](https://github.com/your-org/nuxt-advanced-fetch/commit/4172e3e))
- Playground config ([93f9def](https://github.com/your-org/nuxt-advanced-fetch/commit/93f9def))
- Playground package name ([9d1f978](https://github.com/your-org/nuxt-advanced-fetch/commit/9d1f978))
- Package name ([110aaaa](https://github.com/your-org/nuxt-advanced-fetch/commit/110aaaa))
- Update README.md ([84474f1](https://github.com/your-org/nuxt-advanced-fetch/commit/84474f1))
- Imporve plugin types ([d6ca5d4](https://github.com/your-org/nuxt-advanced-fetch/commit/d6ca5d4))

### ❤️ Contributors

- Богдан Гоголь <bogd2288@gmail.com>

