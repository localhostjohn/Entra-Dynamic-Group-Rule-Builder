# Entra Dynamic Group Rule Builder

A lightweight, browser-based tool for composing Microsoft Entra ID dynamic membership rules. I built it to make common identity administration tasks easier to understand and to practise translating membership requirements into rule syntax.

## What it does

The current application supports user and device rule modes, condition building, a generated rule expression, a plain-English preview, quick presets, copying the result and downloading it as a text file. It is implemented as a static HTML, CSS and JavaScript application.

The tool generates candidate expressions; it does not connect to Microsoft Graph, read tenant data, create groups or validate a rule against a live Entra tenant. Always review the output against Microsoft's current supported properties and operators before using it in an authorised environment.

## Run locally

Clone the repository and open `index.html` in a modern browser:

```bash
git clone https://github.com/localhostjohn/Entra-Dynamic-Group-Rule-Builder.git
cd Entra-Dynamic-Group-Rule-Builder
```

No build step is required for the current static application. Open the file in your browser or serve the directory with a local development server.

## Example learning scenario

A lab administrator wants to create a dynamic group for enabled users in a fictional Finance department. The builder can generate a candidate expression such as:

```text
(user.department -eq "Finance") and (user.accountEnabled -eq true)
```

The administrator should then check the expression in the actual Entra rule editor, validate the intended membership and review the impact of any associated group-based assignments before saving. The example uses fictional data and does not represent an employer's configuration.

## GitHub Pages

The application can be hosted as a static GitHub Pages site. The repository contains `index.html` at its root. If Pages is enabled, the expected project URL is:

[Entra Dynamic Group Rule Builder](https://localhostjohn.github.io/Entra-Dynamic-Group-Rule-Builder/)

The URL is provided as the expected deployment location, not as a claim that the live deployment has been verified. You can also use the local version without publishing the application.

## Infrastructure and identity learning

This project demonstrates practical interest in identity administration, dynamic membership, rule syntax and creating small tools to reduce repetitive administrative work. It complements hands-on learning with Active Directory, Microsoft Entra ID, Intune and PowerShell.

Potential future improvements include additional supported attributes, more advanced logical grouping, automated syntax tests and improved rule validation guidance. These are not presented as completed features.

## Security and limitations

- No tenant credentials or API permissions are required for the current static tool.
- Do not paste real user information or confidential organisational values into public examples or screenshots.
- Generated rules must be reviewed and validated before being used for security-sensitive or application-assignment groups.
- This is an independent learning project and is not affiliated with or endorsed by Microsoft.

## References

- [Microsoft Entra dynamic membership rules](https://learn.microsoft.com/en-us/entra/identity/users/groups-dynamic-membership)
- [Microsoft Entra documentation](https://learn.microsoft.com/en-us/entra/)

## Author

John Weekes — [GitHub](https://github.com/localhostjohn) · [LinkedIn](https://www.linkedin.com/in/weekesjohn/)

Developed as part of my infrastructure and cloud engineering learning portfolio. No employer infrastructure or internal configuration is included.
