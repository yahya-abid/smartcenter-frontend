# SmartCenter Frontend

Early frontend prototype for the SmartCenter education-management dashboard. It demonstrates student, teacher, group, attendance, payment and reporting interfaces with sample data. The [full-stack SmartCenter prototype](https://github.com/yahya-abid/smartcenter) is the primary portfolio project.

**Status:** Frontend prototype. Sample data and UI interactions are for demonstration.

## Stack and architecture

Next.js 16 App Router, React 19, TypeScript, Tailwind CSS, and client-side exports using jsPDF, jsPDF-AutoTable and SheetJS. Routes live in `src/app/` with dashboard screens under `src/app/app/`. Shared navigation and interface components live under `src/components/`. The inspected attendance screen uses React state and mock history.

## Run locally

Use Node.js 24 LTS and npm. The dependency lockfile and npm scripts are checked against the repository.


```bash
git clone https://github.com/yahya-abid/smartcenter-frontend.git
cd smartcenter-frontend
npm ci
npm run dev
```

Open [localhost:3000/app](http://localhost:3000/app). Try `/app/attendance` and `/app/reports` using the included example data. `npm run lint` and `npm run build` are available. A browser run and public screenshot are pending.

## Yahya Abid’s contributions

- [Initial frontend setup](https://github.com/yahya-abid/smartcenter-frontend/commit/1483302e1658648aa14f8d165d3850ddaec79f84).
- [Attendance interface](https://github.com/yahya-abid/smartcenter-frontend/commit/b81b41d27659dc58782d0865180d64d93312a2d6).
- [Report and settings UI updates](https://github.com/yahya-abid/smartcenter-frontend/commit/e81f3d30e7aced4d8ff3c0d6a91721857611e590).
