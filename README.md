# Admin panel setup — read before use

This starter currently includes an Admin information page only. A secure owner login and product editor are NOT yet connected.

GitHub Pages is static hosting and cannot safely store passwords or provide a private database. Do not add a password or access token to public website files.

For owner-managed product editing, we must configure a GitHub-authenticated CMS with a supported authentication flow, then test it before relying on it. Until that is completed, update `data/products.json` in the GitHub repository to change product details. Keep repository write access restricted to the owner.
