# Branching Model for Our Project

Our project follows a branching model designed to ensure stability and clarity in development and production environments. Below is an overview of the branches and how we handle feature development and release management.

## 1. Main Branch
- The `main` branch is the production-ready branch.
- This branch is **protected**, meaning no one can push directly to it without going through the appropriate processes, including merging conflict resolution.
- Finalized and conflict-free code should always be merged into the `main` branch for release.

## 2. Dev Branch
- The `dev` branch serves as an integration branch for ongoing development work.
- This branch is always kept **up-to-date** with the `main` branch to ensure that it integrates all the latest production changes.
- All features are merged into `dev` first for testing and integration.
- When you finish working on a feature, merge it into the `dev` branch to resolve any conflicts before you eventually merge into `main`.

## 3. Feature Branch
- Feature branches are created from `dev` to work on new functionality or changes.
- Before starting any new feature, ensure that the `dev` branch is up-to-date with `main`.
- Once you finish a feature, merge it back into the `dev` branch and resolve any potential conflicts that may arise.
- After the feature has been merged into `dev` and tested, create a pull request to merge it into the `main` branch.

## 4. Hotfix Branches
- Hotfix branches are used to quickly address any critical bugs or production issues found after a release.
- These branches are typically created from `main` and must be merged back into both `main` and `dev` after the fix is applied to maintain consistency.

---

## Example of the Git Workflow:

### 1. **Creating a Feature**:
- Pull from `dev` to ensure you are starting with the most up-to-date code.
- Work on your feature.
- Once finished, merge your feature branch into `dev` to resolve conflicts.
- Create a pull request from `dev` to `main` for final approval and merging.

### 2. **Resolving a Hotfix**:
- If there's a critical issue in `main`, create a `hotfix` branch from `main`.
- After fixing the issue, merge the hotfix into both `main` and `dev`.

### 3. **Releasing a New Version**:
#### Example: **Release v1.0.0**
- After several features and bug fixes, you're ready to release a new version of the product.
- **Step 1**: Make sure `dev` is up-to-date with `main`. If there have been any changes to `main`, merge them into `dev`.
- **Step 2**: Create a `release` branch from `dev`, e.g., `release/v1.0.0`.
- **Step 3**: In the `release/v1.0.0` branch, make any final adjustments (version numbers, build configurations, etc.) and run tests to ensure everything is working.
- **Step 4**: Once the release branch is ready, merge it into both `main` and `dev`:
  - Merge `release/v1.0.0` into `main` to finalize the release.
  - Merge `release/v1.0.0` back into `dev` to make sure the changes are reflected in the development branch.
- **Step 5**: Tag the release on the `main` branch with the version number (e.g., `v1.0.0`).

---

![WhatsApp Image 2024-12-10 at 14 47 45_c6bc618b](https://github.com/user-attachments/assets/7ddb9844-5188-49a3-8f75-19288eda0b0a)
