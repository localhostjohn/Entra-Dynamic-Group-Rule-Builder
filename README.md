# Entra Dynamic Group Rule Builder

A simple web-based tool to help build Microsoft Entra ID dynamic membership rules faster and with less guesswork.

This project is designed for IT admins, support engineers, and Intune / Entra administrators who regularly work with dynamic group queries and want a quicker, cleaner way to generate rule syntax.

## Features

- Build Entra ID dynamic user group rules in a simple interface
- Reduce syntax mistakes when writing membership rules manually
- Useful for common attributes such as:
  - Department
  - Job Title
  - Company Name
  - Country
  - Office Location
  - Account Enabled
- Lightweight static HTML tool
- Can be hosted easily with GitHub Pages

## Why I Built This

I work with Azure, Entra ID, and Intune regularly and wanted to create a practical tool that makes everyday admin work easier.

Writing dynamic membership rules manually can be repetitive and easy to get wrong, especially when dealing with multiple conditions. This tool is a simple way to speed that process up and make it more accessible.

## Live Demo

Add your GitHub Pages link here once published:

[View the live tool](https://localhostjohn.github.io/Entra-Dynamic-Group-Rule-Builder/)

## Screenshots

You can add screenshots here later, for example:

```md
![Entra Dynamic Group Rule Builder Screenshot](./screenshot.png)
```

## Tech Stack

- HTML
- CSS
- JavaScript

## Getting Started

### Run locally

1. Clone this repository:
   ```bash
   git clone https://github.com/localhostjohn/Entra-Dynamic-Group-Rule-Builder.git
   ```

2. Open the project folder:
   ```bash
   cd Entra-Dynamic-Group-Rule-Builder
   ```

3. Open `index.html` in your browser

### Deploy with GitHub Pages

1. Push the project to GitHub
2. Go to your repository **Settings**
3. Open **Pages**
4. Under **Build and deployment**, choose:
   - **Source:** Deploy from a branch
   - **Branch:** `main`
   - **Folder:** `/ (root)`
5. Save changes
6. Your site will be published at:

   ```text
   https://localhostjohn.github.io/Entra-Dynamic-Group-Rule-Builder/
   ```

## Example Use Cases

This tool can help with scenarios like:

- Creating a dynamic group for all users in a specific department
- Building a rule for users with a certain job title
- Grouping users from a specific company name
- Filtering enabled accounts only
- Combining multiple rule conditions for more targeted assignments

## Example Rule Output

```text
(user.department -contains "Finance") and (user.accountEnabled -eq true)
```

## Roadmap

Possible future improvements:

- More Entra attributes
- Advanced rule combinations
- Copy-to-clipboard button
- Preset templates for common admin tasks
- Rule validation helper
- Dark mode
- Export / import rule sets

## Contributing

Suggestions and improvements are welcome.

If you would like to improve the project, feel free to fork the repo and submit a pull request.

## License

You can choose a license later, for example MIT.

## Author

Built by John

GitHub: [localhostjohn](https://github.com/localhostjohn)
