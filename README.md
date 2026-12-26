# E-commerce Website with React.js, CSS, and Redux

This repository contains the source code for a E-commerce website built using React.js, CSS, and Redux. This README.md file provides an overview of the project and instructions on how to set it up and customize it for your own use.

[![Stars](https://img.shields.io/github/stars/nixrajput/ecommerce-web-reactjs?label=Stars&style=flat)][repo]
[![Forks](https://img.shields.io/github/forks/nixrajput/ecommerce-web-reactjs?label=Forks&style=flat)][repo]
[![Watchers](https://img.shields.io/github/watchers/nixrajput/ecommerce-web-reactjs?label=Watchers&style=flat)][repo]
[![Contributors](https://img.shields.io/github/contributors/nixrajput/ecommerce-web-reactjs?label=Contributors&style=flat)][repo]

[![GitHub last commit](https://img.shields.io/github/last-commit/nixrajput/ecommerce-web-reactjs?label=Last+Commit&style=flat)][repo]
[![GitHub issues](https://img.shields.io/github/issues/nixrajput/ecommerce-web-reactjs?label=Issues&style=flat)][issues]
[![GitHub pull requests](https://img.shields.io/github/issues-pr/nixrajput/ecommerce-web-reactjs?label=Pull+Requests&style=flat)][pulls]
[![GitHub Licence](https://img.shields.io/github/license/nixrajput/ecommerce-web-reactjs?label=Licence&style=flat)][license]

## Table of Contents

- [E-commerce Website with React.js, CSS, and Redux](#e-commerce-website-with-reactjs-css-and-redux)
  - [Table of Contents](#table-of-contents)
  - [Features](#features)
  - [Sceenshots](#sceenshots)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
  - [Configuration](#configuration)
  - [Usage](#usage)
  - [Deployment](#deployment)
  - [Contributing](#contributing)
  - [License](#license)
  - [Sponsor Me](#sponsor-me)
  - [Connect With Me](#connect-with-me)

## Features

- **Product Listing:** Display a list of products with pagination.
- **Product Details:** View detailed information about a specific product.
- **Shopping Cart:** Add products to the cart and manage quantities.
- **User Authentication:** Register, login, and manage user accounts.
- **Order Management:** Place orders and view order history.
- **State Management:** Use Redux for state management.
- **Responsive Design:** Mobile-friendly and responsive user interface.

## Sceenshots

![Screenshot 1](/screenshots/ecomm-1.png)
![Screenshot 2](/screenshots/ecomm-4.png)
![Screenshot 2](/screenshots/ecomm-2.png)
![Screenshot 2](/screenshots/ecomm-3.png)

## Getting Started

Follow these instructions to get the project up and running on your local machine.

### Prerequisites

You need to have the following software installed on your computer:

- [Node.js](https://nodejs.org/) 26
- [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/) or [Yarn](https://yarnpkg.com/) package manager

### Installation

1. Star the repository.

2. Clone this repository to your local machine using the following command:

   ```bash
   git clone https://github.com/nixrajput/ecommerce-web-reactjs.git
   ```

3. Navigate to the project directory:

   ```bash
   cd ecommerce-web-reactjs
   ```

4. Install the project dependencies:

   If you're using npm (two old packages do not list React 19 yet, so npm needs the flag):

   ```bash
   npm install --legacy-peer-deps
   ```

   If you're using pnpm:

   ```bash
   pnpm install
   ```

   If you're using Yarn:

   ```bash
   yarn install
   ```

## Configuration

Create a `.env.local` file in the root directory and set `VITE_BASE_API_URL` to the API base URL, including the `/api/v1` prefix, for example `https://api.example.com/api/v1`. Vite copies every `VITE_*` variable into the browser bundle, so never put a secret in one.

## Usage

To start the development server and view the website locally, run the following command:

```bash
npm run start
#or
pnpm run start
# or
yarn start
```

This will start the Vite development server, and you can access the website in your web browser at `http://localhost:3000`.

## Deployment

Run `pnpm run build` to create a static production build in the `build/` folder, and deploy that folder to any static host, for example Vercel, Netlify, or GitHub Pages. Configure the host to serve `index.html` for unknown paths, because the app uses client-side routing.

Set `VITE_BASE_API_URL` on the host at build time. Every `VITE_*` value is public in the bundle, so keep secrets on the API server.

## Contributing

If you would like to contribute to this project, feel free to fork the repository, make your changes, and submit a pull request. Please follow the guidelines in the [CONTRIBUTING.md](CONTRIBUTING.md) file.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Sponsor Me

- By sponsoring my efforts, you're not merely contributing to the development of my projects; you're investing in its growth and sustainability.
- Your support empowers me to dedicate more time and resources to improving the project's features, addressing issues, and ensuring its continued relevance in the rapidly evolving landscape of technology.
- Your sponsorship directly fuels innovation, fosters a vibrant community, and helps maintain the project's high standards of quality. Together, we can shape the future of the projects and make a lasting impact in the open-source community.
- Thank you for considering sponsoring my work!

[![Sponsor](https://img.shields.io/static/v1?label=Sponsor&message=%E2%9D%A4&logo=GitHub&color=%23fe8e86)](https://github.com/sponsors/nixrajput)

## Connect With Me

[![GitHub: nixrajput](https://img.shields.io/badge/nixrajput-EFF7F6?logo=GitHub&logoColor=333&link=https://www.github.com/nixrajput)][github]
[![Linkedin: nixrajput](https://img.shields.io/badge/nixrajput-EFF7F6?logo=LinkedIn&logoColor=blue&link=https://www.linkedin.com/in/nixrajput)][linkedin]
[![Instagram: nixrajput](https://img.shields.io/badge/nixrajput-EFF7F6?logo=Instagram&link=https://www.instagram.com/nixrajput)][instagram]
[![Twitter: nixrajput07](https://img.shields.io/badge/nixrajput-EFF7F6?logo=X&logoColor=333&link=https://x.com/nixrajput)][twitter]
[![Telegram: nixrajput](https://img.shields.io/badge/nixrajput-EFF7F6?logo=Telegram&link=https://telegram.me/nixrajput)][telegram]
[![Gmail: nkr.nikhi.nkr@gmail.com](https://img.shields.io/badge/nkr.nikhil.nkr@gmail.com-EFF7F6?logo=Gmail&link=mailto:nkr.nikhil.nkr@gmail.com)][gmail]

[github]: https://github.com/nixrajput
[twitter]: https://twitter.com/nixrajput07
[instagram]: https://instagram.com/nixrajput
[linkedin]: https://linkedin.com/in/nixrajput
[telegram]: https://telegram.me/nixrajput
[gmail]: mailto:nkr.nikhil.nkr@gmail.com

[repo]: https://github.com/nixrajput/ecommerce-web-reactjs
[issues]: https://github.com/nixrajput/ecommerce-web-reactjs/issues
[pulls]: https://github.com/nixrajput/ecommerce-web-reactjs/pulls
[license]: https://github.com/nixrajput/ecommerce-web-reactjs/blob/master/LICENSE
