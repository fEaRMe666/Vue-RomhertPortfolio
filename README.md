# Romhert Alteza Portfolio — Vue Refactor

This project converts the former HTML/CSS portfolio into Vue 3 while preserving the former portfolio's content, page behavior, colors, project arrangement, and tool categories as closely as possible.

## Preserved from the former portfolio

- Transparent navigation with `Home`, `Works`, `Tools`, and `Hire!`
- One selected section displayed at a time
- Original dark background image, pale-yellow headings, gray descriptions, and transparent layout
- Original portrait, logo, project images, tool icons, social images, map, and written content
- All eight projects in their original order without project filters, badges, tags, or template categories
- Original tool categories: `Data`, `Code & Script`, and `Design`
- Original fixed footer arrangement

## Vue functionality

- Vue state controls the active portfolio section
- Vue state controls the selected tool category
- Project and tool content are rendered from reusable data files and components
- Contact form values use Vue state and submit through Web3Forms
- Loading, error, and confirmed-success states are handled in Vue
- The Bootstrap success modal appears only after Web3Forms confirms delivery

## Required environment

- Node.js `^22.18.0 || >=24.12.0`

## Install and run

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

## Allowed packages

The project uses only the packages specified in the project instructions:

- Vue
- Bootstrap
- Bootstrap Icons
- Vite
- `@vitejs/plugin-vue`
- `vite-plugin-vue-devtools`

## Project structure

```text
src/
├── assets/main.css
├── components/
├── data/
├── App.vue
└── main.js

public/images/
├── brand/
├── profile/
├── projects/
├── social/
└── tools/
```

## Contact form email delivery

The `Hire!` form submits to Web3Forms using the access key in:

```text
src/config/contact.js
```

The form includes required-field validation, a hidden bot-check field, a sending state, API error feedback, and a success modal that appears only after a successful response.

Because this is a client-side portfolio, the Web3Forms access key is included in the browser bundle. Web3Forms treats access keys as public identifiers rather than private server secrets. Replace the value in `src/config/contact.js` if the form should send to a different account.

## Submission feedback

- Successful email submissions display an in-portfolio Web3Forms-style confirmation panel with a Go Back button.
