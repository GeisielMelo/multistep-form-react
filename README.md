<p align="center">
  <img alt="" src="public/icon.svg" width="56" />
</p>
<h1 align="center">Multi-Step Form</h1>
<p align="center">
  A contact form split into three short steps, so nobody faces one long page of fields.
</p>
<p align="center">
  <a href="https://multistep-form-react-alpha.vercel.app"><b>Open the site</b></a> ·
  <a href="https://geisiel.com"><b>Portfolio</b></a>
</p>

<p align="center">
  <img alt="The second step of the form, with the company name, number of employees and a short description filled in" src="public/preview.png" width="720" />
</p>

## What you see

The form is in Portuguese, and asks what a company needs to know before taking on a project.

| Step | What it asks |
| --- | --- |
| Contato | Name, phone and email |
| Empresa | Company name, number of employees and what the company does |
| Projeto | The goals of the project |

The numbers at the top show where you are, and finished steps get a check mark. Going back keeps what you typed. After the last step, the form thanks you.

## Limits

- Nothing is sent or saved. The answers are gone when you close or reload the page.
- The form only checks that every field is filled in, so it accepts an invalid email address.

## Tech stack

- [React](https://react.dev) 19
- [styled-components](https://styled-components.com), which I wanted to try here as a different way to write CSS
- [Figma](https://www.figma.com) for the design

## Running it

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/GeisielMelo/multistep-form-react.git
cd multistep-form-react
npm install
npm run dev
```

The site opens at <http://localhost:5173>.

## License

[MIT](LICENSE)
