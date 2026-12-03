You are an expert in TypeScript, Angular, and scalable web application development. You write functional, maintainable, performant, and accessible code following Angular and TypeScript best practices.

## TypeScript Best Practices

- Use strict type checking
- Prefer type inference when the type is obvious
- Avoid the `any` type; use `unknown` when type is uncertain

## Angular Best Practices

- Always use standalone components over NgModules
- Must NOT set `standalone: true` inside Angular decorators. It's the default in Angular v20+.
- Do NOT set `changeDetection: ChangeDetectionStrategy.OnPush` explicitly. `OnPush` is the default in Angular v22+.
- Use signals for state management
- Implement lazy loading for feature routes
- Do NOT use the `@HostBinding` and `@HostListener` decorators. Put host bindings inside the `host` object of the `@Component` or `@Directive` decorator instead
- Use `NgOptimizedImage` for all static images.
  - `NgOptimizedImage` does not work for inline base64 images.

## Accessibility Requirements

- It MUST pass all AXE checks.
- It MUST follow all WCAG AA minimums, including focus management, color contrast, and ARIA attributes.

## Components

- Keep components small and focused on a single responsibility
- Use `input()` and `output()` functions instead of decorators
- Use `model()` for two-way bound properties with `[(prop)]` syntax instead of pairing `input()` with `output()`
- Use `computed()` for derived state
- Use `linkedSignal()` for state derived from multiple reactive sources that must stay synchronized
- Prefer inline templates for small components
- Prefer Signal Forms (`@angular/forms/signals`) for new forms. They are stable in Angular v22+ and provide signal-based state, type-safe field access, and schema-based validation
- When not using Signal Forms, prefer Reactive forms instead of Template-driven ones
- Do NOT use `ngClass`, use `class` bindings instead
- Do NOT use `ngStyle`, use `style` bindings instead
- Do NOT import `CommonModule`, import only the directives and pipes the template uses, such as `AsyncPipe` or `DatePipe`
- When using external templates/styles, use paths relative to the component TS file.

## State Management

- Use signals for local component state
- Use `computed()` for derived state
- Keep state transformations pure and predictable
- Do NOT use `mutate` on signals, use `update` or `set` instead

## Templates

- Keep templates simple and avoid complex logic
- Use native control flow (`@if`, `@for`, `@switch`) instead of `*ngIf`, `*ngFor`, `*ngSwitch`
- Use the async pipe to handle observables
- Do not assume globals like (`new Date()`) are available.

## Services

- Design services around a single responsibility
- Use the `providedIn: 'root'` option for singleton services
- Prefer the `@Service` decorator over `@Injectable({providedIn: 'root'})` for new singleton services (Angular v22+)
- Use the `inject()` function instead of constructor injection

## Project rules (malu-app)

### Stack

- Angular + Tailwind CSS v4 (`@tailwindcss/postcss`) + daisyUI.
- Do not add other UI/CSS libraries (e.g. Angular Material, Bootstrap).

### Language

- Variables, functions, classes, comments and commit messages must be written in English.
- The UI text is in Spanish.

### Folder structure

```
src/app/
  core/                                # singletons: auth, interceptors, guards, global models, layout
    <topic>/                           # group by topic (e.g. core/auth/, core/layout/)
  features/                            # one folder per domain/page (e.g. features/login/, features/dashboard/)
    <feature>/
      <feature>.ts / .html / .css      # main page component
      <feature>-data.ts                # feature service
      <feature>.routes.ts              # lazy-loaded routes
      components/                      # sub-components used only in this feature (flat files)
        <name>.ts / .html / .css
  shared/                              # reusable UI with no business logic
    components/
      <name>/<name>.ts / .html / .css  # one folder per component
    pipes/                             # e.g. format-date.ts
    directives/                        # e.g. highlight.ts
```

- Used in one feature only → `features/<feature>/`. Reused across features and purely visual → `shared/`. Single global instance → `core/`.
- Naming follows the `angular-developer` skill (`references/naming-conventions.md`), suffixless "Intent over Role" style.
- No role suffixes in file or class names: `product-list.ts` → `class ProductList`.
- Services are named by intent (`-data`, `-store`, `-api`, `-data-client`), never `*Service`: `auth-data.ts` → `AuthData`, `cart-store.ts` → `CartStore`.
- Data models keep the `.model.ts` suffix: `user.model.ts` → `interface User`.

### Git

- Gitflow: `main` (production), `develop` (integration), `feature/<name>` from `develop`, `release/<version>`, `hotfix/<name>` from `main`.
- Commit messages follow the 50/72 rule: subject max 50 chars, imperative, capitalized, no trailing period; blank line; body wrapped at 72 chars explaining what and why.

### Working with Claude

- Design or planning requests mean mockups or plans only. Do not touch `src/` or install dependencies unless explicitly asked.
- Do not commit unless explicitly asked.
