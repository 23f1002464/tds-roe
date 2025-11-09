# Matrix Build Demo Repository

This repository demonstrates GitHub Actions matrix builds with artifact management.

## Workflow Features

- **Matrix Strategy**: Builds across multiple OS and Node.js versions
- **Parallel Execution**: 4 different variants running simultaneously
- **Artifact Management**: Uploads build artifacts for each variant
- **Step Identifier**: Includes the required `matrix-d3c3498` step identifier

## Matrix Variants

1. Ubuntu Latest + Node.js 18
2. Ubuntu Latest + Node.js 20  
3. Windows Latest + Node.js 18
4. macOS Latest + Node.js 20

## Artifacts

Each build generates:
- JSON artifact with build metadata
- Text artifact with build status
- Named with prefix: `build-d3c3498-<variant>`

## Contact

Email: your-email@example.com

## Workflow File

Located at: `.github/workflows/matrix-build.yml`



23f1002464@ds.study.iitm.ac.in