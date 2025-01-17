# GitHub Wiki for Energy Access Explorer Repositories

## Initiating and Cloning Repositories

### Cloning the Repositories
The Energy Access Explorer (EAE) consists of four repositories:
1. [Database](https://github.com/energyaccessexplorer/database)
2. [API](https://github.com/energyaccessexplorer/api)
3. [Website](https://github.com/energyaccessexplorer/website)
4. [Tool](https://github.com/energyaccessexplorer/tool)

#### Steps to Clone Each Repository
1. Open your terminal or command prompt.
2. Navigate to the desired parent directory where you want the repositories to be cloned:
   ```bash
   cd /path/to/your/directory
   ```
3. Clone each repository using the following commands:
   ```bash
   git clone https://github.com/energyaccessexplorer/database.git
   git clone https://github.com/energyaccessexplorer/api.git
   git clone https://github.com/energyaccessexplorer/website.git
   git clone https://github.com/energyaccessexplorer/tool.git
   ```

## Configuring the Development Environment

### Prerequisites
Ensure the following software is installed:
- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)
- [Make](https://www.gnu.org/software/make/)
- A Unix-like shell environment (Linux/macOS or Windows with WSL)

### Setting Up the Environment
1. Clone all four repositories as described above.
2. Navigate to the `tool` repository:
   ```bash
   cd tool
   ```
3. Create and edit the `.env` file:
   ```bash
   cp .env.example .env
   nano .env
   ```
   Update the `.env` file with the correct environment variables based on your local setup.
4. Install dependencies:
   ```bash
   npm install
   ```

### Potential Configuration Issues
- **Missing Dependencies**: If `npm install` fails, ensure Node.js and npm are properly installed.
- **Environment Variable Errors**: Double-check your `.env` file for typos or incorrect values.
- **Permission Issues**: Use `sudo` if necessary or adjust permissions on your project directory.

## Deploying Changes

### Deployment Process
1. Build the application:
   ```bash
   make build
   ```
2. Fetching dependencies:
   ```bash
   make deps
   ```
3. For deploying, use:
   ```bash
   make deploy
   ```

### Potential Deployment Issues
- **Build Errors**: Ensure all dependencies are installed and your `.env` file is correctly configured.
- **Server Issues**: Check server logs for detailed error messages.
- **Rollback Challenges**: Always test rollback procedures in a staging environment before production.

## Contributing to the Project

### Contribution Guidelines
1. Fork the repository you wish to contribute to.
2. Create a new branch for your feature or bug fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Commit your changes:
   ```bash
   git add .
   git commit -m "Add your descriptive commit message"
   ```
4. Push your branch:
   ```bash
   git push origin feature/your-feature-name
   ```

### Submitting Pull Requests
1. Open a pull request from your fork to the main repository.
2. Ensure your pull request includes a clear description of the changes.
3. Link any related issues or discussions.
4. Request reviews from relevant team members.

### Code Review and Merging
- Follow the repository’s code style guidelines.
- Address all comments from reviewers before requesting approval.
- Only project maintainers should merge pull requests once approved.
