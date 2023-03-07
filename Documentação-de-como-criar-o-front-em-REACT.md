### Criação do projeto de Frontend React

React is a JavaScript library for creating user interfaces. Working with React requires that [Node.js](https://nodejs.org/) is installed. We can find the installation instructions [on the Node.js download page](https://nodejs.org/en/download).

Entre no diretório do projeto pelo CMD > `npx create-react-app frontend`
Este comando irá criar um projeto REACT com o nome 'frontend'.


![image](https://user-images.githubusercontent.com/13774108/223448759-fe649dd3-8815-40dd-96f8-8bb436e80175.png)

### Creating a React UI

After the app creation process is complete, we'll install [Bootstrap](https://getbootstrap.com/), [React Router](https://reactrouter.com/), and [reactstrap](https://reactstrap.github.io/) in the frontend directory:

`npm install --save bootstrap@5.1 react-cookie@4.1.1 react-router-dom@5.3.0 reactstrap@8.10.0`


We'll be using Bootstrap's CSS and reactstrap's components to create a better-looking UI, and React Router components to handle navigability around the application.

Let's add Bootstrap's CSS file as an import in app/src/index.js


