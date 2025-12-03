# Quickstart: Docusaurus Landing Page

This quickstart guide provides instructions to get the Docusaurus project with the custom landing page up and running locally.

## Prerequisites

- Node.js (v18 or higher)
- npm or Yarn (preferably Yarn)

## Setup

1.  **Clone the repository (if not already cloned)**:

    ```bash
    git clone [REPOSITORY_URL]
    cd [REPOSITORY_DIRECTORY]
    ```

2.  **Navigate to the project root**:

    ```bash
    cd D:\SH\learning\SDD-Lab\cloude-projects\hackathon\hackathon-book
    ```

3.  **Install dependencies**:

    ```bash
    yarn install
    ```
    or
    ```bash
    npm install
    ```

4.  **Start the Docusaurus development server**:

    ```bash
    yarn start
    ```
    or
    ```bash
    npm start
    ```

    This will start a local development server, usually accessible at `http://localhost:3000`. The custom landing page will be visible at the root URL.

## Building for Production

To build the static site for deployment:

```bash
yarn build
```
    or
```bash
npm run build
```

The built static assets will be located in the `build/` directory.