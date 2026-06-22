# NGP TechWorld Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a bilingual (Arabic RTL / English LTR) marketing website for NGP TechWorld with a React SPA frontend and a Laravel API + Filament admin backend, in a decoupled monorepo under `frontend-design/`.

**Architecture:** `frontend-design/frontend` is a Vite + React 18 SPA (React Router, Tailwind, RTL-first) that fetches dynamic content (projects, services) from `frontend-design/backend`, a Laravel 11 JSON API with a Filament admin panel and MySQL/MariaDB storage. Static UI copy lives in a frontend i18n dictionary; dynamic content lives in the DB with dual-language columns.

**Tech Stack:** Laravel 11, Filament 3, MySQL/MariaDB, PHP 8.2+, Pest (Laravel tests); Vite 5, React 18, React Router 6, Tailwind CSS 3, Vitest + React Testing Library.

## Global Constraints

- Brand colors (exact): bg-deep `#1A0F26`, primary `#301D3D`, accent `#6B4E8E`, accent-hover `#8160A8`, accent-light `#9678BE`, accent-lighter `#C5B2E0`, text `#F3EEF8`, text-muted `#B5A6C7`, text-faint `#897A9E`, card-bg `rgba(255,255,255,0.025)`, border `rgba(255,255,255,0.08)`.
- Page background gradient: `linear-gradient(172deg,#1A0F26,#2A1A3C 65%,#301D3D)`.
- Fonts: Cairo (AR), Poppins (EN + all numerals/logo), JetBrains Mono (kickers/labels) — loaded from Google Fonts.
- Default language is **Arabic (`ar`)**, default `dir="rtl"`. English is `ltr`.
- Container max-width 1200px (Project Detail & About: 1040px), horizontal padding 26px.
- Use logical CSS properties (`start`/`end`, `*-inline-*`) so directional UI mirrors with `dir`.
- Responsive breakpoint: ≤860px collapses multi-col grids to 1 (grid3 → 2 cols), hides desktop nav links.
- All dynamic text fields are dual-language: `*_ar` / `*_en`. API returns both; frontend picks by current lang.
- Routes: `/`, `/services`, `/portfolio`, `/portfolio/:slug`, `/about`, `/contact`, plus a 404.
- Email `info@ngptechworld.com`, phone `+963 11 234 5678` (display `dir="ltr"`).
- Copyright line: `© 2026 NGP TechWorld. All rights reserved.` / `© 2026 NGP TechWorld. جميع الحقوق محفوظة.`
- Logo assets copied from `design_handoff_ngp_website/assets/` (`ngp-logo-white.png`, `ngp-logo-dark.png`, `ngp-mark-white.png`).
- Commit after every task with a conventional-commit message. (Run `git init` in `frontend-design/` as part of Task 1 — the repo does not yet exist.)
- All exact UI copy, service data, project data, icon SVG paths, and gradient maps are in **Appendix A** (frontend i18n) and **Appendix B** (backend seed data). Use those verbatim.

---

## Phase 0 — Scaffolding

### Task 1: Backend Laravel scaffold + DB + CORS + git

**Files:**
- Create: `frontend-design/backend/` (full Laravel 11 app via installer)
- Modify: `frontend-design/backend/.env`
- Create: `frontend-design/backend/.env.example`
- Create: `frontend-design/.gitignore`

**Interfaces:**
- Produces: a running Laravel app at `http://127.0.0.1:8000`, MySQL connection named `mysql`, CORS allowing `http://localhost:5173`.

- [ ] **Step 1: Create the monorepo dir and git**

```bash
mkdir -p "frontend-design"
cd "frontend-design"
git init
printf "node_modules/\n/backend/vendor/\n/backend/.env\n/backend/storage/*.key\n/frontend/dist/\n.DS_Store\n" > .gitignore
```

- [ ] **Step 2: Create the Laravel app**

```bash
composer create-project laravel/laravel backend
```

- [ ] **Step 3: Configure DB + frontend URL in `.env`**

Edit `frontend-design/backend/.env` — set:

```
APP_NAME="NGP TechWorld"
APP_URL=http://127.0.0.1:8000
FRONTEND_URL=http://localhost:5173

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ngp_techworld
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=log
MAIL_FROM_ADDRESS="no-reply@ngptechworld.com"
MAIL_FROM_NAME="${APP_NAME}"
CONTACT_NOTIFY_EMAIL=info@ngptechworld.com
CONTACT_MAIL_ENABLED=false
```

Copy the same keys (with empty/example secret values) into `frontend-design/backend/.env.example`.

- [ ] **Step 4: Create the database**

```bash
mysql -uroot -e "CREATE DATABASE IF NOT EXISTS ngp_techworld CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```
(If `mysql` CLI is unavailable, create `ngp_techworld` via the local DB GUI — phpMyAdmin/HeidiSQL.)

- [ ] **Step 5: Configure CORS**

Laravel 11 ships `config/cors.php` only after publishing. Publish and edit it:

```bash
cd frontend-design/backend
php artisan config:publish cors
```

Edit `config/cors.php`:

```php
'paths' => ['api/*'],
'allowed_methods' => ['*'],
'allowed_origins' => [env('FRONTEND_URL', 'http://localhost:5173')],
'allowed_headers' => ['*'],
```

- [ ] **Step 6: Verify the app boots**

Run: `php artisan migrate` then `php artisan serve`
Expected: migrations run against `ngp_techworld`; server starts at `http://127.0.0.1:8000`. Stop the server (Ctrl-C).

- [ ] **Step 7: Commit**

```bash
git add -A && git commit -m "chore: scaffold Laravel backend with MySQL + CORS"
```

---

### Task 2: Frontend Vite + React + Tailwind scaffold + tokens + fonts

**Files:**
- Create: `frontend-design/frontend/` (Vite React app)
- Create: `frontend-design/frontend/tailwind.config.js`
- Create: `frontend-design/frontend/postcss.config.js`
- Create: `frontend-design/frontend/src/styles/tokens.css`
- Modify: `frontend-design/frontend/src/index.css`
- Modify: `frontend-design/frontend/index.html`
- Modify: `frontend-design/frontend/vite.config.js`
- Create: `frontend-design/frontend/.env.example`
- Copy: logo assets into `frontend-design/frontend/public/assets/`

**Interfaces:**
- Produces: Tailwind theme exposing brand colors via `theme.extend.colors` (e.g. `bg-accent`, `text-accent-light`), CSS variables in `:root`, dev server on `5173` with `/api` proxy to `:8000`.

- [ ] **Step 1: Scaffold Vite React app**

```bash
cd frontend-design
npm create vite@latest frontend -- --template react
cd frontend
npm install
npm install react-router-dom
npm install -D tailwindcss@3 postcss autoprefixer vitest @testing-library/react @testing-library/jest-dom jsdom
npx tailwindcss init -p
```

- [ ] **Step 2: Copy logo assets**

```bash
mkdir -p public/assets
cp "../../design_handoff_ngp_website/assets/ngp-logo-white.png" public/assets/
cp "../../design_handoff_ngp_website/assets/ngp-logo-dark.png" public/assets/
cp "../../design_handoff_ngp_website/assets/ngp-mark-white.png" public/assets/
```

- [ ] **Step 3: Configure Tailwind** — `tailwind.config.js`:

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{js,jsx}'],
  theme: {
    extend: {
      colors: {
        deep: '#1A0F26',
        primary: '#301D3D',
        accent: '#6B4E8E',
        'accent-hover': '#8160A8',
        'accent-light': '#9678BE',
        'accent-lighter': '#C5B2E0',
        ink: '#F3EEF8',
        muted: '#B5A6C7',
        faint: '#897A9E',
        soft: '#C9BCD9',
      },
      fontFamily: {
        cairo: ["'Cairo'", 'sans-serif'],
        poppins: ["'Poppins'", 'sans-serif'],
        mono: ["'JetBrains Mono'", 'monospace'],
      },
      maxWidth: { site: '1200px', narrow: '1040px' },
      borderRadius: { card: '18px', panel: '24px' },
      boxShadow: {
        cardhover: '0 24px 50px -24px rgba(107,78,142,.55)',
        btnhover: '0 14px 30px -10px rgba(107,78,142,.7)',
      },
    },
  },
  plugins: [],
}
```

- [ ] **Step 4: Tokens + base CSS** — create `src/styles/tokens.css`:

```css
:root {
  --bg-deep:#1A0F26; --primary:#301D3D; --accent:#6B4E8E;
  --accent-hover:#8160A8; --accent-light:#9678BE; --accent-lighter:#C5B2E0;
  --ink:#F3EEF8; --muted:#B5A6C7; --faint:#897A9E; --soft:#C9BCD9;
  --card-bg:rgba(255,255,255,.025); --border:rgba(255,255,255,.08);
  --border-accent:rgba(150,120,190,.3);
  --page-bg:linear-gradient(172deg,#1A0F26,#2A1A3C 65%,#301D3D);
}
@keyframes ngpFloat{0%,100%{transform:translateY(0)}50%{transform:translateY(-12px)}}
@keyframes ngpRot{to{transform:rotate(360deg)}}
@keyframes fadeUp{from{transform:translateY(12px)}to{transform:translateY(0)}}
.view-enter{animation:fadeUp .4s ease}
.card-lift{transition:transform .35s cubic-bezier(.2,.7,.2,1),border-color .35s,box-shadow .35s}
.card-lift:hover{transform:translateY(-6px);border-color:rgba(150,120,190,.6)!important;box-shadow:var(--tw-shadow,0 24px 50px -24px rgba(107,78,142,.55))}
```

Replace `src/index.css` with:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
@import './styles/tokens.css';

*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{background:var(--bg-deep);-webkit-font-smoothing:antialiased;color:var(--ink)}
::selection{background:#6B4E8E;color:#fff}
::-webkit-scrollbar{width:10px}
::-webkit-scrollbar-track{background:#1A0F26}
::-webkit-scrollbar-thumb{background:#3a2a55;border-radius:8px}
a{text-decoration:none;color:inherit}
input,textarea,button{font-family:inherit}
[dir="rtl"]{font-family:'Cairo',sans-serif}
[dir="ltr"]{font-family:'Poppins','Cairo',sans-serif}
```

- [ ] **Step 5: Fonts in `index.html`** — inside `<head>` add:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700;800&family=Cairo:wght@400;500;600;700;800&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
```

Set `<html lang="ar" dir="rtl">` and `<title>NGP TechWorld</title>`.

- [ ] **Step 6: Vite proxy + Vitest config** — `vite.config.js`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: { proxy: { '/api': 'http://127.0.0.1:8000' } },
  test: { environment: 'jsdom', globals: true, setupFiles: './src/test/setup.js' },
})
```

Create `src/test/setup.js`:

```js
import '@testing-library/jest-dom'
```

Add to `package.json` scripts: `"test": "vitest run"`.

Create `frontend/.env.example`:

```
VITE_API_BASE_URL=/api
```

- [ ] **Step 7: Verify build + dev**

Run: `npm run build`
Expected: build succeeds with Tailwind classes available. Then `npm run dev` serves on `5173`.

- [ ] **Step 8: Commit**

```bash
cd frontend-design && git add -A && git commit -m "chore: scaffold Vite React frontend with Tailwind, tokens, fonts"
```

---

## Phase 1 — Backend (API + Admin)

### Task 3: Migrations

**Files:**
- Create: `backend/database/migrations/xxxx_create_services_table.php`
- Create: `backend/database/migrations/xxxx_create_projects_table.php`
- Create: `backend/database/migrations/xxxx_create_team_members_table.php`
- Create: `backend/database/migrations/xxxx_create_project_links_table.php`
- Create: `backend/database/migrations/xxxx_create_contacts_table.php`

**Interfaces:**
- Produces: tables `services`, `projects`, `team_members`, `project_links`, `contacts` with the exact columns below.

- [ ] **Step 1: Generate migrations**

```bash
cd frontend-design/backend
php artisan make:migration create_services_table
php artisan make:migration create_projects_table
php artisan make:migration create_team_members_table
php artisan make:migration create_project_links_table
php artisan make:migration create_contacts_table
```

- [ ] **Step 2: Fill `services` schema** (inside `up()`):

```php
Schema::create('services', function (Blueprint $table) {
    $table->id();
    $table->string('icon_key');
    $table->string('title_ar');
    $table->string('title_en');
    $table->text('description_ar');
    $table->text('description_en');
    $table->json('features_ar');
    $table->json('features_en');
    $table->unsignedInteger('order')->default(0);
    $table->timestamps();
});
```

- [ ] **Step 3: Fill `projects` schema:**

```php
Schema::create('projects', function (Blueprint $table) {
    $table->id();
    $table->string('slug')->unique();
    $table->enum('category', ['web','mobile','ai','design','erp']);
    $table->string('client');
    $table->unsignedSmallInteger('year');
    $table->enum('status', ['completed','in_progress'])->default('completed');
    $table->string('name_ar');
    $table->string('name_en');
    $table->string('short_ar');
    $table->string('short_en');
    $table->text('description_ar');
    $table->text('description_en');
    $table->string('cover_image')->nullable();
    $table->json('gallery')->nullable();
    $table->string('video_url')->nullable();
    $table->boolean('featured')->default(false);
    $table->unsignedInteger('order')->default(0);
    $table->timestamps();
});
```

- [ ] **Step 4: Fill `team_members` schema:**

```php
Schema::create('team_members', function (Blueprint $table) {
    $table->id();
    $table->foreignId('project_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->string('role_ar');
    $table->string('role_en');
    $table->json('tasks_ar');
    $table->json('tasks_en');
    $table->string('avatar')->nullable();
    $table->unsignedInteger('order')->default(0);
    $table->timestamps();
});
```

- [ ] **Step 5: Fill `project_links` schema:**

```php
Schema::create('project_links', function (Blueprint $table) {
    $table->id();
    $table->foreignId('project_id')->constrained()->cascadeOnDelete();
    $table->enum('type', ['website','github','behance','instagram','facebook','linkedin','x','whatsapp','other']);
    $table->string('url');
    $table->unsignedInteger('order')->default(0);
    $table->timestamps();
});
```

- [ ] **Step 6: Fill `contacts` schema:**

```php
Schema::create('contacts', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email');
    $table->string('phone')->nullable();
    $table->text('message');
    $table->timestamps();
});
```

- [ ] **Step 7: Run migrations**

Run: `php artisan migrate`
Expected: all 5 tables created, no errors.

- [ ] **Step 8: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(db): add migrations for services, projects, team, links, contacts"
```

---

### Task 4: Eloquent models

**Files:**
- Create: `backend/app/Models/Service.php`
- Create: `backend/app/Models/Project.php`
- Create: `backend/app/Models/TeamMember.php`
- Create: `backend/app/Models/ProjectLink.php`
- Create: `backend/app/Models/Contact.php`

**Interfaces:**
- Produces: `Project` with `teamMembers()` and `links()` relations; JSON casts on `features_*`, `tasks_*`, `gallery`; route-model binding on `Project` by `slug`.

- [ ] **Step 1: `Service.php`**

```php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;

class Service extends Model
{
    protected $guarded = [];
    protected $casts = ['features_ar' => 'array', 'features_en' => 'array'];
}
```

- [ ] **Step 2: `Project.php`**

```php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Project extends Model
{
    protected $guarded = [];
    protected $casts = ['gallery' => 'array', 'featured' => 'boolean'];

    public function getRouteKeyName(): string { return 'slug'; }

    public function teamMembers(): HasMany { return $this->hasMany(TeamMember::class)->orderBy('order'); }
    public function links(): HasMany { return $this->hasMany(ProjectLink::class)->orderBy('order'); }
}
```

- [ ] **Step 3: `TeamMember.php`**

```php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;

class TeamMember extends Model
{
    protected $guarded = [];
    protected $casts = ['tasks_ar' => 'array', 'tasks_en' => 'array'];
    public function project() { return $this->belongsTo(Project::class); }
}
```

- [ ] **Step 4: `ProjectLink.php`**

```php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;

class ProjectLink extends Model
{
    protected $guarded = [];
    public function project() { return $this->belongsTo(Project::class); }
}
```

- [ ] **Step 5: `Contact.php`**

```php
<?php
namespace App\Models;
use Illuminate\Database\Eloquent\Model;

class Contact extends Model
{
    protected $fillable = ['name', 'email', 'phone', 'message'];
}
```

- [ ] **Step 6: Verify via tinker**

Run: `php artisan tinker --execute="echo App\Models\Project::count();"`
Expected: prints `0` (no error → models load).

- [ ] **Step 7: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(models): add Eloquent models with relations and casts"
```

---

### Task 5: Seeders

**Files:**
- Create: `backend/database/seeders/ServiceSeeder.php`
- Create: `backend/database/seeders/ProjectSeeder.php`
- Create: `backend/database/seeders/AdminUserSeeder.php`
- Modify: `backend/database/seeders/DatabaseSeeder.php`

**Interfaces:**
- Consumes: models from Task 4.
- Produces: 7 services, 6 projects (each with team members + links), 1 admin user (`admin@ngptechworld.com` / `password`). Data verbatim from **Appendix B**.

- [ ] **Step 1: Write `ServiceSeeder.php`** using the 7-service array in **Appendix B.1** (each row: `icon_key`, `title_ar/en`, `description_ar/en`, `features_ar/en`, `order`). Pattern:

```php
<?php
namespace Database\Seeders;
use App\Models\Service;
use Illuminate\Database\Seeder;

class ServiceSeeder extends Seeder
{
    public function run(): void
    {
        Service::query()->delete();
        foreach (\App\Support\SeedData::services() as $i => $s) {
            Service::create($s + ['order' => $i]);
        }
    }
}
```

- [ ] **Step 2: Create `backend/app/Support/SeedData.php`** holding two static methods `services()` and `projects()` returning the arrays in **Appendix B.1** and **B.2** verbatim. (Keeping data in one class avoids duplication between seeder and tests.)

- [ ] **Step 3: Write `ProjectSeeder.php`:**

```php
<?php
namespace Database\Seeders;
use App\Models\Project;
use Illuminate\Database\Seeder;

class ProjectSeeder extends Seeder
{
    public function run(): void
    {
        foreach (\App\Support\SeedData::projects() as $i => $p) {
            $team = $p['team']; $links = $p['links']; $featured = $p['featured'] ?? false;
            unset($p['team'], $p['links'], $p['featured']);
            $project = Project::create($p + ['order' => $i, 'featured' => $featured]);
            foreach ($team as $j => $m) { $project->teamMembers()->create($m + ['order' => $j]); }
            foreach ($links as $j => $l) { $project->links()->create($l + ['order' => $j]); }
        }
    }
}
```

- [ ] **Step 4: Write `AdminUserSeeder.php`:**

```php
<?php
namespace Database\Seeders;
use App\Models\User;
use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;

class AdminUserSeeder extends Seeder
{
    public function run(): void
    {
        User::updateOrCreate(
            ['email' => 'admin@ngptechworld.com'],
            ['name' => 'NGP Admin', 'password' => Hash::make('password')],
        );
    }
}
```

- [ ] **Step 5: Wire `DatabaseSeeder.php`:**

```php
public function run(): void
{
    $this->call([ServiceSeeder::class, ProjectSeeder::class, AdminUserSeeder::class]);
}
```

- [ ] **Step 6: Seed + verify**

Run: `php artisan migrate:fresh --seed`
Then: `php artisan tinker --execute="echo App\Models\Service::count().'/'.App\Models\Project::count().'/'.App\Models\TeamMember::count();"`
Expected: `7/6/12`.

- [ ] **Step 7: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(db): seed services, projects with team/links, admin user"
```

---

### Task 6: API resources, controllers, routes (services + projects)

**Files:**
- Create: `backend/app/Http/Resources/ServiceResource.php`
- Create: `backend/app/Http/Resources/ProjectListResource.php`
- Create: `backend/app/Http/Resources/ProjectResource.php`
- Create: `backend/app/Http/Controllers/Api/ServiceController.php`
- Create: `backend/app/Http/Controllers/Api/ProjectController.php`
- Modify: `backend/bootstrap/app.php` (enable api routes) and create `backend/routes/api.php`
- Test: `backend/tests/Feature/Api/ServicesApiTest.php`, `backend/tests/Feature/Api/ProjectsApiTest.php`

**Interfaces:**
- Produces these endpoints/JSON shapes (frontend in Phase 2 depends on these exact keys):
  - `GET /api/services` → `{ data: [ { id, icon_key, title_ar, title_en, description_ar, description_en, features_ar:[], features_en:[] } ] }`
  - `GET /api/projects` (optional `?category=`) → `{ data: [ { id, slug, category, client, year, status, name_ar, name_en, short_ar, short_en, cover_image, featured } ] }`
  - `GET /api/projects/{slug}` → `{ data: { ...list fields, description_ar, description_en, gallery:[], video_url, team:[{name, role_ar, role_en, tasks_ar:[], tasks_en:[], avatar}], links:[{type, url}] } }`

- [ ] **Step 1: Enable API routing**

```bash
cd frontend-design/backend
php artisan install:api
```
(This installs Sanctum + creates `routes/api.php` + wires it in `bootstrap/app.php`. Sanctum is harmless here; public routes need no auth.)

- [ ] **Step 2: Write failing test `ServicesApiTest.php`**

```php
<?php
use App\Models\Service;
use function Pest\Laravel\getJson;

it('returns seeded services ordered', function () {
    $this->seed(\Database\Seeders\ServiceSeeder::class);
    getJson('/api/services')
        ->assertOk()
        ->assertJsonCount(7, 'data')
        ->assertJsonStructure(['data' => [['id','icon_key','title_ar','title_en','description_ar','description_en','features_ar','features_en']]]);
});
```

- [ ] **Step 3: Run it — expect FAIL**

Run: `php artisan test --filter=ServicesApiTest`
Expected: FAIL (404 / route not defined).

- [ ] **Step 4: Write `ServiceResource.php`**

```php
<?php
namespace App\Http\Resources;
use Illuminate\Http\Resources\Json\JsonResource;

class ServiceResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id,
            'icon_key' => $this->icon_key,
            'title_ar' => $this->title_ar,
            'title_en' => $this->title_en,
            'description_ar' => $this->description_ar,
            'description_en' => $this->description_en,
            'features_ar' => $this->features_ar,
            'features_en' => $this->features_en,
        ];
    }
}
```

- [ ] **Step 5: Write `ServiceController.php`**

```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Http\Resources\ServiceResource;
use App\Models\Service;

class ServiceController extends Controller
{
    public function index()
    {
        return ServiceResource::collection(Service::orderBy('order')->get());
    }
}
```

- [ ] **Step 6: Add route in `routes/api.php`**

```php
use App\Http\Controllers\Api\ServiceController;
use App\Http\Controllers\Api\ProjectController;

Route::get('/services', [ServiceController::class, 'index']);
Route::get('/projects', [ProjectController::class, 'index']);
Route::get('/projects/{project}', [ProjectController::class, 'show']);
```

- [ ] **Step 7: Run services test — expect PASS**

Run: `php artisan test --filter=ServicesApiTest`
Expected: PASS.

- [ ] **Step 8: Write `ProjectsApiTest.php`**

```php
<?php
use function Pest\Laravel\getJson;

beforeEach(fn () => $this->seed(\Database\Seeders\ProjectSeeder::class));

it('lists all projects', function () {
    getJson('/api/projects')->assertOk()->assertJsonCount(6, 'data');
});

it('filters projects by category', function () {
    getJson('/api/projects?category=web')->assertOk()->assertJsonCount(2, 'data');
});

it('shows a project with team and links by slug', function () {
    getJson('/api/projects/e-learning-platform')
        ->assertOk()
        ->assertJsonPath('data.slug', 'e-learning-platform')
        ->assertJsonStructure(['data' => ['description_ar','gallery','video_url','team' => [['name','role_ar','tasks_ar']], 'links' => [['type','url']]]]);
});
```

- [ ] **Step 9: Write `ProjectListResource.php` and `ProjectResource.php`**

`ProjectListResource.php`:

```php
<?php
namespace App\Http\Resources;
use Illuminate\Http\Resources\Json\JsonResource;

class ProjectListResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id, 'slug' => $this->slug, 'category' => $this->category,
            'client' => $this->client, 'year' => $this->year, 'status' => $this->status,
            'name_ar' => $this->name_ar, 'name_en' => $this->name_en,
            'short_ar' => $this->short_ar, 'short_en' => $this->short_en,
            'cover_image' => $this->cover_image ? asset('storage/'.$this->cover_image) : null,
            'featured' => $this->featured,
        ];
    }
}
```

`ProjectResource.php`:

```php
<?php
namespace App\Http\Resources;
use Illuminate\Http\Resources\Json\JsonResource;

class ProjectResource extends JsonResource
{
    public function toArray($request): array
    {
        return [
            'id' => $this->id, 'slug' => $this->slug, 'category' => $this->category,
            'client' => $this->client, 'year' => $this->year, 'status' => $this->status,
            'name_ar' => $this->name_ar, 'name_en' => $this->name_en,
            'short_ar' => $this->short_ar, 'short_en' => $this->short_en,
            'description_ar' => $this->description_ar, 'description_en' => $this->description_en,
            'cover_image' => $this->cover_image ? asset('storage/'.$this->cover_image) : null,
            'gallery' => collect($this->gallery ?? [])->map(fn ($p) => asset('storage/'.$p)),
            'video_url' => $this->video_url,
            'team' => $this->teamMembers->map(fn ($m) => [
                'name' => $m->name, 'role_ar' => $m->role_ar, 'role_en' => $m->role_en,
                'tasks_ar' => $m->tasks_ar, 'tasks_en' => $m->tasks_en,
                'avatar' => $m->avatar ? asset('storage/'.$m->avatar) : null,
            ]),
            'links' => $this->links->map(fn ($l) => ['type' => $l->type, 'url' => $l->url]),
        ];
    }
}
```

- [ ] **Step 10: Write `ProjectController.php`**

```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Http\Resources\ProjectListResource;
use App\Http\Resources\ProjectResource;
use App\Models\Project;
use Illuminate\Http\Request;

class ProjectController extends Controller
{
    public function index(Request $request)
    {
        $query = Project::orderBy('order');
        if ($request->filled('category') && $request->category !== 'all') {
            $query->where('category', $request->category);
        }
        return ProjectListResource::collection($query->get());
    }

    public function show(Project $project)
    {
        $project->load(['teamMembers', 'links']);
        return new ProjectResource($project);
    }
}
```

- [ ] **Step 11: Run projects test — expect PASS**

Run: `php artisan test --filter=ProjectsApiTest`
Expected: PASS (3 tests). (Slug `e-learning-platform` comes from Appendix B.2.)

- [ ] **Step 12: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(api): services and projects endpoints with resources + tests"
```

---

### Task 7: Contact endpoint + Mailable

**Files:**
- Create: `backend/app/Http/Controllers/Api/ContactController.php`
- Create: `backend/app/Http/Requests/StoreContactRequest.php`
- Create: `backend/app/Mail/ContactReceived.php`
- Create: `backend/resources/views/mail/contact-received.blade.php`
- Modify: `backend/routes/api.php`
- Test: `backend/tests/Feature/Api/ContactApiTest.php`

**Interfaces:**
- Consumes: nothing from prior tasks beyond `Contact` model.
- Produces: `POST /api/contact` accepting `{ name, email, phone?, message }`; returns `201 { message }`; stores a `Contact`; sends `ContactReceived` mail to `config('mail.contact_notify')` only when `CONTACT_MAIL_ENABLED=true`. Throttled to 5/min.

- [ ] **Step 1: Add config** — append to `backend/config/mail.php` return array:

```php
'contact_notify' => env('CONTACT_NOTIFY_EMAIL', 'info@ngptechworld.com'),
'contact_enabled' => env('CONTACT_MAIL_ENABLED', false),
```

- [ ] **Step 2: Write failing test `ContactApiTest.php`**

```php
<?php
use App\Models\Contact;
use App\Mail\ContactReceived;
use Illuminate\Support\Facades\Mail;
use function Pest\Laravel\postJson;

it('stores a contact submission', function () {
    Mail::fake();
    postJson('/api/contact', [
        'name' => 'Sara', 'email' => 'sara@example.com',
        'phone' => '+963999', 'message' => 'Hello there',
    ])->assertCreated();
    expect(Contact::where('email', 'sara@example.com')->exists())->toBeTrue();
});

it('validates required fields', function () {
    postJson('/api/contact', ['name' => ''])
        ->assertStatus(422)
        ->assertJsonValidationErrors(['name', 'email', 'message']);
});

it('sends mail when enabled', function () {
    config(['mail.contact_enabled' => true]);
    Mail::fake();
    postJson('/api/contact', ['name' => 'A', 'email' => 'a@b.com', 'message' => 'Hi there now']);
    Mail::assertSent(ContactReceived::class);
});
```

- [ ] **Step 3: Run — expect FAIL**

Run: `php artisan test --filter=ContactApiTest`
Expected: FAIL (route missing).

- [ ] **Step 4: Write `StoreContactRequest.php`**

```php
<?php
namespace App\Http\Requests;
use Illuminate\Foundation\Http\FormRequest;

class StoreContactRequest extends FormRequest
{
    public function authorize(): bool { return true; }
    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:120'],
            'email' => ['required', 'email', 'max:160'],
            'phone' => ['nullable', 'string', 'max:40'],
            'message' => ['required', 'string', 'min:5', 'max:3000'],
        ];
    }
}
```

- [ ] **Step 5: Write `ContactReceived.php`**

```php
<?php
namespace App\Mail;
use App\Models\Contact;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Mail\Mailables\Envelope;
use Illuminate\Queue\SerializesModels;

class ContactReceived extends Mailable
{
    use Queueable, SerializesModels;
    public function __construct(public Contact $contact) {}
    public function envelope(): Envelope { return new Envelope(subject: 'New contact message — NGP TechWorld'); }
    public function content(): Content { return new Content(view: 'mail.contact-received'); }
}
```

Create `resources/views/mail/contact-received.blade.php`:

```blade
<h2>New contact message</h2>
<p><strong>Name:</strong> {{ $contact->name }}</p>
<p><strong>Email:</strong> {{ $contact->email }}</p>
<p><strong>Phone:</strong> {{ $contact->phone ?: '-' }}</p>
<p><strong>Message:</strong></p>
<p>{{ $contact->message }}</p>
```

- [ ] **Step 6: Write `ContactController.php`**

```php
<?php
namespace App\Http\Controllers\Api;
use App\Http\Controllers\Controller;
use App\Http\Requests\StoreContactRequest;
use App\Mail\ContactReceived;
use App\Models\Contact;
use Illuminate\Support\Facades\Mail;

class ContactController extends Controller
{
    public function store(StoreContactRequest $request)
    {
        $contact = Contact::create($request->validated());
        if (config('mail.contact_enabled')) {
            Mail::to(config('mail.contact_notify'))->send(new ContactReceived($contact));
        }
        return response()->json(['message' => 'received'], 201);
    }
}
```

- [ ] **Step 7: Add throttled route** in `routes/api.php`:

```php
use App\Http\Controllers\Api\ContactController;

Route::post('/contact', [ContactController::class, 'store'])->middleware('throttle:5,1');
```

- [ ] **Step 8: Run — expect PASS**

Run: `php artisan test --filter=ContactApiTest`
Expected: PASS (3 tests).

- [ ] **Step 9: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(api): contact endpoint with validation, storage, optional mail"
```

---

### Task 8: Filament admin panel

**Files:**
- Create: `backend/app/Providers/Filament/AdminPanelProvider.php` (generated)
- Create: `backend/app/Filament/Resources/ProjectResource.php` (+ generated pages)
- Create: `backend/app/Filament/Resources/ServiceResource.php` (+ pages)
- Create: `backend/app/Filament/Resources/ContactResource.php` (+ pages)
- Modify: `backend/app/Models/User.php` (implement `FilamentUser`)
- Run: storage symlink for uploaded images

**Interfaces:**
- Consumes: models from Task 4.
- Produces: `/admin` login (admin user from Task 5); CRUD for Projects (with cover + gallery upload, team & links relation managers, AR/EN fields), Services (AR/EN + features repeater + icon_key select), Contacts (read-only).

- [ ] **Step 1: Install Filament**

```bash
cd frontend-design/backend
composer require filament/filament:"^3.2"
php artisan filament:install --panels
php artisan storage:link
```
When prompted for panel id, accept `admin`.

- [ ] **Step 2: Allow admin login** — in `app/Models/User.php` implement gate:

```php
use Filament\Models\Contracts\FilamentUser;
use Filament\Panel;

class User extends Authenticatable implements FilamentUser
{
    // ...existing...
    public function canAccessPanel(Panel $panel): bool
    {
        return str_ends_with($this->email, '@ngptechworld.com');
    }
}
```

- [ ] **Step 3: Generate resources**

```bash
php artisan make:filament-resource Service --generate
php artisan make:filament-resource Project --generate
php artisan make:filament-resource Contact --generate
```

- [ ] **Step 4: Configure `ServiceResource` form** — replace the generated `form()` schema with:

```php
use Filament\Forms;
// ...
return $form->schema([
    Forms\Components\TextInput::make('icon_key')->required()
        ->helperText('one of: web, mobile, design, erp, cloud, ai, support'),
    Forms\Components\TextInput::make('title_ar')->required(),
    Forms\Components\TextInput::make('title_en')->required(),
    Forms\Components\Textarea::make('description_ar')->required(),
    Forms\Components\Textarea::make('description_en')->required(),
    Forms\Components\TagsInput::make('features_ar'),
    Forms\Components\TagsInput::make('features_en'),
    Forms\Components\TextInput::make('order')->numeric()->default(0),
]);
```

- [ ] **Step 5: Configure `ProjectResource` form** — set schema:

```php
return $form->schema([
    Forms\Components\TextInput::make('slug')->required()->unique(ignoreRecord: true),
    Forms\Components\Select::make('category')->required()
        ->options(['web'=>'Web','mobile'=>'Mobile','ai'=>'AI','design'=>'Design','erp'=>'ERP']),
    Forms\Components\TextInput::make('client')->required(),
    Forms\Components\TextInput::make('year')->numeric()->required(),
    Forms\Components\Select::make('status')->options(['completed'=>'Completed','in_progress'=>'In progress'])->default('completed'),
    Forms\Components\Toggle::make('featured'),
    Forms\Components\TextInput::make('name_ar')->required(),
    Forms\Components\TextInput::make('name_en')->required(),
    Forms\Components\TextInput::make('short_ar')->required(),
    Forms\Components\TextInput::make('short_en')->required(),
    Forms\Components\Textarea::make('description_ar')->required(),
    Forms\Components\Textarea::make('description_en')->required(),
    Forms\Components\FileUpload::make('cover_image')->image()->directory('projects'),
    Forms\Components\FileUpload::make('gallery')->image()->multiple()->directory('projects/gallery'),
    Forms\Components\TextInput::make('video_url')->url(),
    Forms\Components\TextInput::make('order')->numeric()->default(0),
]);
```

- [ ] **Step 6: Add relation managers for Project** team + links

```bash
php artisan make:filament-relation-manager ProjectResource teamMembers name
php artisan make:filament-relation-manager ProjectResource links url
```

In `TeamMembersRelationManager` form schema:

```php
return $form->schema([
    Forms\Components\TextInput::make('name')->required(),
    Forms\Components\TextInput::make('role_ar')->required(),
    Forms\Components\TextInput::make('role_en')->required(),
    Forms\Components\TagsInput::make('tasks_ar'),
    Forms\Components\TagsInput::make('tasks_en'),
    Forms\Components\FileUpload::make('avatar')->image()->directory('team'),
    Forms\Components\TextInput::make('order')->numeric()->default(0),
]);
```

In `LinksRelationManager` form schema:

```php
return $form->schema([
    Forms\Components\Select::make('type')->required()->options([
        'website'=>'Website','github'=>'GitHub','behance'=>'Behance','instagram'=>'Instagram',
        'facebook'=>'Facebook','linkedin'=>'LinkedIn','x'=>'X','whatsapp'=>'WhatsApp','other'=>'Other',
    ]),
    Forms\Components\TextInput::make('url')->url()->required(),
    Forms\Components\TextInput::make('order')->numeric()->default(0),
]);
```

Register both in `ProjectResource::getRelations()`:

```php
public static function getRelations(): array
{
    return [RelationManagers\TeamMembersRelationManager::class, RelationManagers\LinksRelationManager::class];
}
```

- [ ] **Step 7: Make `ContactResource` read-only** — in `ContactResource.php`:

```php
public static function canCreate(): bool { return false; }
public static function canEdit($record): bool { return false; }
```
Remove the `Create`/`Edit` page routes from `getPages()`, keeping `index` and `view` only. Ensure the table shows `name`, `email`, `phone`, `created_at`.

- [ ] **Step 8: Verify admin loads**

Run: `php artisan serve` then visit `http://127.0.0.1:8000/admin`, log in with `admin@ngptechworld.com` / `password`.
Expected: dashboard with Projects, Services, Contacts; opening a project shows team + links relation tabs; seeded data visible. Stop the server.

- [ ] **Step 9: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(admin): Filament panel for projects, services, contacts"
```

---

## Phase 2 — Frontend (React SPA)

### Task 9: i18n — LanguageContext + static UI dictionary

**Files:**
- Create: `frontend/src/i18n/ui.js`
- Create: `frontend/src/i18n/LanguageContext.jsx`
- Test: `frontend/src/i18n/LanguageContext.test.jsx`

**Interfaces:**
- Produces:
  - `ui` object with `ui.ar` and `ui.en` (all static copy from **Appendix A.1**).
  - `LanguageProvider` (wraps app) + `useLang()` hook returning `{ lang, dir, isAr, t, toggle, pick }` where `t` is the current UI dict, `pick(obj, field)` returns `obj[field+'_'+lang]`, `toggle()` switches `ar`↔`en` and updates `document.documentElement` `lang`/`dir`.

- [ ] **Step 1: Create `ui.js`** — export `const ui = { ar: {...}, en: {...} }` using **Appendix A.1** verbatim.

- [ ] **Step 2: Write failing test `LanguageContext.test.jsx`**

```jsx
import { render, screen, fireEvent } from '@testing-library/react'
import { LanguageProvider, useLang } from './LanguageContext'

function Probe() {
  const { lang, dir, toggle, pick } = useLang()
  const obj = { name_ar: 'مرحبا', name_en: 'Hello' }
  return (
    <div>
      <span data-testid="lang">{lang}</span>
      <span data-testid="dir">{dir}</span>
      <span data-testid="picked">{pick(obj, 'name')}</span>
      <button onClick={toggle}>t</button>
    </div>
  )
}

test('defaults to arabic rtl and toggles to english ltr', () => {
  render(<LanguageProvider><Probe /></LanguageProvider>)
  expect(screen.getByTestId('lang').textContent).toBe('ar')
  expect(screen.getByTestId('dir').textContent).toBe('rtl')
  expect(screen.getByTestId('picked').textContent).toBe('مرحبا')
  fireEvent.click(screen.getByText('t'))
  expect(screen.getByTestId('lang').textContent).toBe('en')
  expect(screen.getByTestId('dir').textContent).toBe('ltr')
  expect(screen.getByTestId('picked').textContent).toBe('Hello')
  expect(document.documentElement.dir).toBe('ltr')
})
```

- [ ] **Step 3: Run — expect FAIL**

Run: `npm test -- LanguageContext`
Expected: FAIL (module not found).

- [ ] **Step 4: Write `LanguageContext.jsx`**

```jsx
import { createContext, useContext, useEffect, useState, useCallback } from 'react'
import { ui } from './ui'

const LanguageContext = createContext(null)

export function LanguageProvider({ children }) {
  const [lang, setLang] = useState('ar')
  const dir = lang === 'ar' ? 'rtl' : 'ltr'

  useEffect(() => {
    document.documentElement.lang = lang
    document.documentElement.dir = dir
  }, [lang, dir])

  const toggle = useCallback(() => setLang((l) => (l === 'ar' ? 'en' : 'ar')), [])
  const pick = useCallback((obj, field) => obj?.[`${field}_${lang}`], [lang])

  const value = { lang, dir, isAr: lang === 'ar', t: ui[lang], toggle, pick }
  return <LanguageContext.Provider value={value}>{children}</LanguageContext.Provider>
}

export function useLang() {
  const ctx = useContext(LanguageContext)
  if (!ctx) throw new Error('useLang must be used within LanguageProvider')
  return ctx
}
```

- [ ] **Step 5: Run — expect PASS**

Run: `npm test -- LanguageContext`
Expected: PASS.

- [ ] **Step 6: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(i18n): LanguageProvider + bilingual UI dictionary"
```

---

### Task 10: API client + content helpers (icons, gradients)

**Files:**
- Create: `frontend/src/lib/api.js`
- Create: `frontend/src/lib/visuals.js`
- Test: `frontend/src/lib/visuals.test.js`

**Interfaces:**
- Produces:
  - `api.getServices()`, `api.getProjects(category?)`, `api.getProject(slug)`, `api.postContact(payload)` — all return parsed JSON (`.data` unwrapped for resource collections/items); throw on non-2xx.
  - `visuals.coverFor(category)` → CSS gradient string; `visuals.galleryBgs()` → array of 4 gradients; `visuals.iconPaths` → `{ web, mobile, design, erp, cloud, ai, support, quality, innovation, commit, transparency }` (inner SVG markup strings); `visuals.initials(name)` → up to 2 initials.

- [ ] **Step 1: Write failing test `visuals.test.js`**

```js
import { coverFor, galleryBgs, iconPaths, initials } from './visuals'

test('coverFor returns a gradient and falls back to web', () => {
  expect(coverFor('web')).toContain('linear-gradient')
  expect(coverFor('unknown')).toBe(coverFor('web'))
})
test('galleryBgs returns four gradients', () => {
  expect(galleryBgs()).toHaveLength(4)
})
test('iconPaths covers all service + value keys', () => {
  ['web','mobile','design','erp','cloud','ai','support','quality','innovation','commit','transparency']
    .forEach((k) => expect(typeof iconPaths[k]).toBe('string'))
})
test('initials takes first two words', () => {
  expect(initials('Karim Salem')).toBe('KS')
})
```

- [ ] **Step 2: Run — expect FAIL**

Run: `npm test -- visuals`
Expected: FAIL.

- [ ] **Step 3: Write `visuals.js`** using the icon paths + gradient maps from **Appendix A.2**:

```js
export const iconPaths = { /* from Appendix A.2 */ }

const coverMap = {
  web: 'linear-gradient(135deg,#6B4E8E,#301D3D)',
  mobile: 'linear-gradient(135deg,#8160A8,#3A2649)',
  design: 'linear-gradient(135deg,#5A3E78,#241636)',
  ai: 'linear-gradient(135deg,#7657A0,#2A1A3C)',
  erp: 'linear-gradient(135deg,#4E3A6B,#301D3D)',
}
export const coverFor = (k) => coverMap[k] || coverMap.web
export const galleryBgs = () => [
  'linear-gradient(135deg,#6B4E8E,#3A2649)',
  'linear-gradient(135deg,#5A3E78,#241636)',
  'linear-gradient(135deg,#8160A8,#2A1A3C)',
  'linear-gradient(135deg,#4E3A6B,#301D3D)',
]
export const initials = (name = '') =>
  name.trim().split(/\s+/).map((w) => w[0]).slice(0, 2).join('')
```

- [ ] **Step 4: Run — expect PASS**

Run: `npm test -- visuals`
Expected: PASS.

- [ ] **Step 5: Write `api.js`**

```js
const BASE = import.meta.env.VITE_API_BASE_URL || '/api'

async function req(path, options) {
  const res = await fetch(`${BASE}${path}`, {
    headers: { Accept: 'application/json', ...(options?.body ? { 'Content-Type': 'application/json' } : {}) },
    ...options,
  })
  if (!res.ok) {
    const err = new Error(`API ${res.status}`)
    err.status = res.status
    try { err.body = await res.json() } catch { /* ignore */ }
    throw err
  }
  return res.status === 204 ? null : res.json()
}

export const api = {
  getServices: async () => (await req('/services')).data,
  getProjects: async (category) =>
    (await req(`/projects${category && category !== 'all' ? `?category=${category}` : ''}`)).data,
  getProject: async (slug) => (await req(`/projects/${slug}`)).data,
  postContact: (payload) => req('/contact', { method: 'POST', body: JSON.stringify(payload) }),
}
```

- [ ] **Step 6: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): API client + visual helpers (icons, gradients)"
```

---

### Task 11: App shell — router, Navbar, Footer, scroll-to-top

**Files:**
- Modify: `frontend/src/main.jsx`
- Create: `frontend/src/App.jsx`
- Create: `frontend/src/components/Navbar.jsx`
- Create: `frontend/src/components/Footer.jsx`
- Create: `frontend/src/components/ScrollToTop.jsx`
- Create: `frontend/src/components/Icon.jsx`
- Create: `frontend/src/pages/NotFound.jsx`
- Modify: `frontend/src/index.css` (background wrapper handled in App)

**Interfaces:**
- Consumes: `useLang` (Task 9), `iconPaths` (Task 10).
- Produces:
  - `<Icon path={iconPaths.web} size={24} stroke="#C5B2E0" />` — renders an inline stroke SVG; `fill` variant via `fill` prop.
  - Routed layout: `App` renders `<Navbar/>`, page background gradient wrapper, `<Outlet/>`, `<Footer/>`. Routes wired to page components (placeholders until their tasks).

- [ ] **Step 1: Write `Icon.jsx`**

```jsx
export default function Icon({ path, size = 24, stroke = 'currentColor', fill = 'none', strokeWidth = 2 }) {
  return (
    <svg width={size} height={size} viewBox="0 0 24 24" fill={fill} stroke={stroke}
      strokeWidth={strokeWidth} strokeLinecap="round" strokeLinejoin="round"
      dangerouslySetInnerHTML={{ __html: path }} />
  )
}
```

- [ ] **Step 2: Write `ScrollToTop.jsx`**

```jsx
import { useEffect } from 'react'
import { useLocation } from 'react-router-dom'

export default function ScrollToTop() {
  const { pathname } = useLocation()
  useEffect(() => { window.scrollTo(0, 0) }, [pathname])
  return null
}
```

- [ ] **Step 3: Write `Navbar.jsx`**

```jsx
import { Link, NavLink } from 'react-router-dom'
import { useLang } from '../i18n/LanguageContext'

const linkClass = 'text-soft hover:text-white transition-colors text-[15px] cursor-pointer'

export default function Navbar() {
  const { t, toggle } = useLang()
  const links = [
    ['/', t.navHome], ['/services', t.navServices], ['/portfolio', t.navPortfolio],
    ['/about', t.navAbout], ['/contact', t.navContact],
  ]
  return (
    <nav className="sticky top-0 z-50 border-b border-[var(--border)]" style={{ backdropFilter: 'blur(16px)', background: 'rgba(26,15,38,.78)' }}>
      <div className="mx-auto flex max-w-site items-center gap-5 px-[26px] py-3.5">
        <Link to="/" className="flex items-center">
          <img src="/assets/ngp-logo-white.png" alt="NGP TechWorld" className="h-[34px] w-auto" />
        </Link>
        <div data-navlinks className="mx-auto flex items-center gap-6">
          {links.map(([to, label]) => (
            <NavLink key={to} to={to} end={to === '/'} className={linkClass}>{label}</NavLink>
          ))}
        </div>
        <button onClick={toggle} className="btn min-w-[42px] rounded-full border border-white/15 bg-transparent px-3 py-2 font-poppins text-[13px] font-semibold text-ink">
          {t.langBtn}
        </button>
        <Link to="/contact" className="btn-p rounded-full bg-accent px-5 py-2.5 text-[14px] font-semibold text-white">
          {t.navCta}
        </Link>
      </div>
    </nav>
  )
}
```

Add to `index.css` a media query for `[data-navlinks]`:

```css
@media (max-width:860px){ [data-navlinks]{display:none!important} }
.btn{transition:transform .25s,box-shadow .25s,background .25s;cursor:pointer}
.btn:hover{transform:translateY(-2px)}
.btn-p{transition:transform .25s,box-shadow .25s,background .25s;cursor:pointer}
.btn-p:hover{transform:translateY(-2px);box-shadow:0 14px 30px -10px rgba(107,78,142,.7);background:#8160A8!important}
```

- [ ] **Step 4: Write `Footer.jsx`**

```jsx
import { Link } from 'react-router-dom'
import { useLang } from '../i18n/LanguageContext'

export default function Footer() {
  const { t } = useLang()
  return (
    <footer className="mt-5 border-t border-[var(--border)]" style={{ background: 'rgba(0,0,0,.22)' }}>
      <div data-grid3 className="mx-auto grid max-w-site gap-[30px] px-[26px] pb-[30px] pt-[46px]" style={{ gridTemplateColumns: '1.4fr 1fr 1fr' }}>
        <div>
          <img src="/assets/ngp-logo-white.png" alt="NGP TechWorld" className="mb-3.5 h-[38px] w-auto" />
          <p className="max-w-[280px] text-[14px] leading-[1.7] text-faint">{t.footTagline}</p>
        </div>
        <div>
          <div className="mb-3.5 text-[15px] font-semibold">{t.footQuick}</div>
          <div className="flex flex-col gap-2.5 text-[14px] text-muted">
            <Link to="/" className="hover:text-white">{t.navHome}</Link>
            <Link to="/services" className="hover:text-white">{t.navServices}</Link>
            <Link to="/portfolio" className="hover:text-white">{t.navPortfolio}</Link>
            <Link to="/about" className="hover:text-white">{t.navAbout}</Link>
          </div>
        </div>
        <div>
          <div className="mb-3.5 text-[15px] font-semibold">{t.navContact}</div>
          <div className="flex flex-col gap-2.5 text-[14px] text-muted">
            <span dir="ltr">info@ngptechworld.com</span>
            <span dir="ltr">+963 11 234 5678</span>
          </div>
        </div>
      </div>
      <div className="border-t border-white/[.06] px-[26px] py-5 text-center text-[13px] text-[#6B5A80]">{t.footRights}</div>
    </footer>
  )
}
```

- [ ] **Step 5: Write `App.jsx`**

```jsx
import { Outlet } from 'react-router-dom'
import Navbar from './components/Navbar'
import Footer from './components/Footer'
import ScrollToTop from './components/ScrollToTop'

export default function App() {
  return (
    <div style={{ background: 'var(--page-bg)', minHeight: '100vh', overflowX: 'hidden', position: 'relative' }}>
      <div style={{ position: 'fixed', inset: 0, pointerEvents: 'none', zIndex: 0,
        background: 'radial-gradient(820px 480px at 84% -6%,rgba(107,78,142,.28),transparent 60%),radial-gradient(680px 460px at 6% 22%,rgba(107,78,142,.14),transparent 55%)' }} />
      <ScrollToTop />
      <Navbar />
      <div style={{ position: 'relative', zIndex: 1 }}>
        <Outlet />
      </div>
      <Footer />
    </div>
  )
}
```

- [ ] **Step 6: Write `NotFound.jsx`**

```jsx
import { Link } from 'react-router-dom'
import { useLang } from '../i18n/LanguageContext'

export default function NotFound() {
  const { isAr } = useLang()
  return (
    <section className="mx-auto max-w-site px-[26px] py-[120px] text-center">
      <h1 className="mb-4 text-[44px] font-extrabold">404</h1>
      <p className="mb-8 text-muted">{isAr ? 'الصفحة غير موجودة' : 'Page not found'}</p>
      <Link to="/" className="btn-p rounded-xl bg-accent px-7 py-3.5 font-semibold text-white">
        {isAr ? 'العودة للرئيسية' : 'Back home'}
      </Link>
    </section>
  )
}
```

- [ ] **Step 7: Wire router in `main.jsx`**

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { createBrowserRouter, RouterProvider } from 'react-router-dom'
import { LanguageProvider } from './i18n/LanguageContext'
import App from './App'
import Home from './pages/Home'
import Services from './pages/Services'
import Portfolio from './pages/Portfolio'
import ProjectDetail from './pages/ProjectDetail'
import About from './pages/About'
import Contact from './pages/Contact'
import NotFound from './pages/NotFound'
import './index.css'

const router = createBrowserRouter([
  { path: '/', element: <App />, children: [
    { index: true, element: <Home /> },
    { path: 'services', element: <Services /> },
    { path: 'portfolio', element: <Portfolio /> },
    { path: 'portfolio/:slug', element: <ProjectDetail /> },
    { path: 'about', element: <About /> },
    { path: 'contact', element: <Contact /> },
    { path: '*', element: <NotFound /> },
  ]},
])

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <LanguageProvider>
      <RouterProvider router={router} />
    </LanguageProvider>
  </React.StrictMode>,
)
```

- [ ] **Step 8: Add temporary page stubs** so the app compiles. Create each of `Home.jsx`, `Services.jsx`, `Portfolio.jsx`, `ProjectDetail.jsx`, `About.jsx`, `Contact.jsx` in `src/pages/` with a minimal placeholder (replaced in later tasks):

```jsx
export default function Page() { return <div className="view-enter mx-auto max-w-site px-[26px] py-20" /> }
```
(Name each function appropriately, e.g. `Home`.)

- [ ] **Step 9: Verify dev render**

Run: `npm run dev` and open `http://localhost:5173`.
Expected: navbar (logo, links, lang toggle, CTA) + footer render over the gradient; clicking the lang toggle flips dir to LTR and labels to English; routes navigate without full reload; unknown URL shows 404. Stop dev server.

- [ ] **Step 10: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): app shell — router, navbar, footer, scroll-to-top, icon"
```

---

### Task 12: Shared content components

**Files:**
- Create: `frontend/src/components/SectionHeader.jsx`
- Create: `frontend/src/components/ServiceCard.jsx`
- Create: `frontend/src/components/ProjectCover.jsx`
- Create: `frontend/src/components/ProjectCard.jsx`
- Create: `frontend/src/components/TeamCard.jsx`
- Create: `frontend/src/components/CTASection.jsx`
- Create: `frontend/src/components/Lightbox.jsx`
- Create: `frontend/src/components/Button.jsx`
- Test: `frontend/src/components/ProjectCard.test.jsx`

**Interfaces:**
- Consumes: `useLang`, `Icon`, `visuals`.
- Produces (used by pages in Tasks 13–18):
  - `<SectionHeader kicker title sub? center? as="h2"|"h1" />`
  - `<ServiceCard service />` — `service` has `icon_key, title_*, description_*, features_*`.
  - `<ProjectCover project height />` — renders real `cover_image` if present, else category gradient + stripes + faint mark; optional status chip via `showStatus`.
  - `<ProjectCard project />` — links to `/portfolio/${project.slug}`.
  - `<TeamCard member />` — `member` has `name, role_*, tasks_*, avatar`.
  - `<CTASection />`
  - `<Lightbox bg label onClose />`
  - `<Button to|href|onClick variant="primary"|"outline">…</Button>`

- [ ] **Step 1: Write `Button.jsx`**

```jsx
import { Link } from 'react-router-dom'

export default function Button({ to, href, onClick, variant = 'primary', type, children, className = '' }) {
  const base = variant === 'primary'
    ? 'btn-p bg-accent text-white'
    : 'btn border border-white/[.18] bg-white/[.03] text-ink'
  const cls = `${base} inline-block rounded-xl px-7 py-[15px] text-[15px] font-semibold ${className}`
  if (to) return <Link to={to} className={cls}>{children}</Link>
  if (href) return <a href={href} className={cls}>{children}</a>
  return <button type={type || 'button'} onClick={onClick} className={cls}>{children}</button>
}
```

- [ ] **Step 2: Write `SectionHeader.jsx`**

```jsx
export default function SectionHeader({ kicker, title, sub, center = true, as = 'h2' }) {
  const H = as
  const size = as === 'h1' ? 'text-[44px] font-extrabold' : 'text-[38px] font-bold'
  return (
    <div className={`mb-11 ${center ? 'text-center' : ''}`}>
      {kicker && <div className="mb-2.5 font-mono text-[13px] text-accent-light">// {kicker}</div>}
      <H className={`mb-3.5 ${size}`}>{title}</H>
      {sub && <p className="mx-auto max-w-[560px] text-[17px] text-muted">{sub}</p>}
    </div>
  )
}
```

- [ ] **Step 3: Write `ServiceCard.jsx`**

```jsx
import Icon from './Icon'
import { iconPaths } from '../lib/visuals'
import { useLang } from '../i18n/LanguageContext'

export default function ServiceCard({ service }) {
  const { pick } = useLang()
  const features = pick(service, 'features') || []
  return (
    <div className="card-lift rounded-card border border-[var(--border)] bg-[var(--card-bg)] p-8 shadow-cardhover">
      <div className="mb-5 flex h-[54px] w-[54px] items-center justify-center rounded-[14px]"
        style={{ background: 'linear-gradient(135deg,rgba(107,78,142,.4),rgba(150,120,190,.2))', color: '#C5B2E0' }}>
        <Icon path={iconPaths[service.icon_key]} size={24} stroke="#C5B2E0" />
      </div>
      <h3 className="mb-2 text-[20px] font-semibold">{pick(service, 'title')}</h3>
      <p className="mb-[18px] text-[14.5px] leading-[1.65] text-muted">{pick(service, 'description')}</p>
      <div className="flex flex-col gap-2.5 border-t border-white/[.07] pt-4">
        {features.map((f, i) => (
          <div key={i} className="flex items-center gap-2.5 text-[13.5px] text-soft">
            <Icon path='<polyline points="20 6 9 17 4 12"/>' size={15} stroke="#9678BE" strokeWidth={3} />
            {f}
          </div>
        ))}
      </div>
    </div>
  )
}
```

- [ ] **Step 4: Write `ProjectCover.jsx`**

```jsx
import { coverFor } from '../lib/visuals'

export default function ProjectCover({ project, height = 190, statusLabel, rounded = false }) {
  const real = project.cover_image
  return (
    <div className="relative flex items-center justify-center overflow-hidden"
      style={{ height, borderRadius: rounded ? 20 : 0,
        background: real ? `center/cover no-repeat url(${real})` : coverFor(project.category) }}>
      {!real && (
        <>
          <div className="absolute inset-0" style={{ background: 'repeating-linear-gradient(45deg,transparent 0 12px,rgba(0,0,0,.1) 12px 24px)' }} />
          <img src="/assets/ngp-mark-white.png" alt="" className="relative w-auto opacity-40" style={{ height: height > 250 ? 96 : 54 }} />
        </>
      )}
      {statusLabel && (
        <span className="absolute bottom-3.5 font-mono text-[11px]" style={{ insetInlineEnd: 14, color: '#301D3D', background: 'rgba(255,255,255,.85)', padding: '3px 10px', borderRadius: 20 }}>
          {statusLabel}
        </span>
      )}
    </div>
  )
}
```

- [ ] **Step 5: Write `ProjectCard.jsx`**

```jsx
import { Link } from 'react-router-dom'
import ProjectCover from './ProjectCover'
import { useLang } from '../i18n/LanguageContext'

export default function ProjectCard({ project }) {
  const { pick, t } = useLang()
  const statusLabel = project.status === 'completed' ? t.statusCompleted : t.statusInProgress
  return (
    <Link to={`/portfolio/${project.slug}`}
      className="card-lift block overflow-hidden rounded-card border border-[var(--border)] bg-[var(--card-bg)] shadow-cardhover">
      <ProjectCover project={project} height={190} statusLabel={statusLabel} />
      <div className="p-[22px]">
        <div className="mb-1.5 text-[12.5px] text-accent-light">{t.catLabels[project.category]} · {project.year}</div>
        <h3 className="mb-2 text-[19px] font-semibold">{pick(project, 'name')}</h3>
        <p className="text-[13.5px] leading-[1.6] text-muted">{pick(project, 'short')}</p>
      </div>
    </Link>
  )
}
```

- [ ] **Step 6: Write `TeamCard.jsx`**

```jsx
import { useLang } from '../i18n/LanguageContext'
import { initials } from '../lib/visuals'

export default function TeamCard({ member }) {
  const { pick } = useLang()
  const tasks = pick(member, 'tasks') || []
  return (
    <div className="rounded-card border border-[var(--border)] bg-[var(--card-bg)] p-6">
      <div className="mb-4 flex items-center gap-3.5">
        {member.avatar
          ? <img src={member.avatar} alt={member.name} className="h-[54px] w-[54px] rounded-full object-cover" />
          : <div className="flex h-[54px] w-[54px] items-center justify-center rounded-full font-poppins text-[18px] font-bold text-white" style={{ background: 'linear-gradient(135deg,#6B4E8E,#9678BE)' }}>{initials(member.name)}</div>}
        <div>
          <div className="text-[17px] font-semibold">{member.name}</div>
          <div className="text-[13.5px] text-accent-light">{pick(member, 'role')}</div>
        </div>
      </div>
      <div className="flex flex-col gap-2">
        {tasks.map((tk, i) => (
          <div key={i} className="flex items-start gap-2.5 text-[13.5px] text-soft">
            <span className="mt-2 h-[5px] w-[5px] flex-none rounded-full" style={{ background: '#9678BE' }} />
            {tk}
          </div>
        ))}
      </div>
    </div>
  )
}
```

- [ ] **Step 7: Write `CTASection.jsx`**

```jsx
import Button from './Button'
import { useLang } from '../i18n/LanguageContext'

export default function CTASection() {
  const { t } = useLang()
  return (
    <section className="mx-auto max-w-site px-[26px] pb-[90px]">
      <div className="rounded-panel border border-[var(--border-accent)] p-14 text-center"
        style={{ background: 'linear-gradient(135deg,rgba(107,78,142,.25),rgba(48,29,61,.4))' }}>
        <h2 className="mb-3.5 text-[34px] font-bold">{t.ctaTitle}</h2>
        <p className="mb-7 text-[17px] text-soft">{t.ctaSub}</p>
        <Button to="/contact">{t.ctaBtn}</Button>
      </div>
    </section>
  )
}
```

- [ ] **Step 8: Write `Lightbox.jsx`**

```jsx
import { useLang } from '../i18n/LanguageContext'

export default function Lightbox({ bg, label, onClose }) {
  const { isAr } = useLang()
  return (
    <div onClick={onClose} className="fixed inset-0 z-[100] flex items-center justify-center p-10"
      style={{ background: 'rgba(10,6,16,.9)', backdropFilter: 'blur(6px)', cursor: 'zoom-out' }}>
      <div className="relative flex items-center justify-center overflow-hidden rounded-2xl border border-white/[.12]"
        style={{ width: 'min(900px,90vw)', aspectRatio: '4/3', background: bg }}>
        <div className="absolute inset-0" style={{ background: 'repeating-linear-gradient(45deg,transparent 0 16px,rgba(0,0,0,.1) 16px 32px)' }} />
        <span className="relative font-mono text-white/80">{label}</span>
      </div>
      <div className="absolute top-6 flex h-11 w-11 items-center justify-center rounded-full text-[22px] text-white"
        style={{ insetInlineStart: 24, background: 'rgba(255,255,255,.1)' }}>✕</div>
    </div>
  )
}
```

- [ ] **Step 9: Write test `ProjectCard.test.jsx`**

```jsx
import { render, screen } from '@testing-library/react'
import { MemoryRouter } from 'react-router-dom'
import { LanguageProvider } from '../i18n/LanguageContext'
import ProjectCard from './ProjectCard'

const project = { slug: 'demo', category: 'web', year: 2024, status: 'completed',
  name_ar: 'مشروع', name_en: 'Demo', short_ar: 'وصف', short_en: 'desc', cover_image: null }

test('renders arabic name and links to detail', () => {
  render(<LanguageProvider><MemoryRouter><ProjectCard project={project} /></MemoryRouter></LanguageProvider>)
  expect(screen.getByText('مشروع')).toBeInTheDocument()
  expect(screen.getByRole('link')).toHaveAttribute('href', '/portfolio/demo')
})
```

Run: `npm test -- ProjectCard`
Expected: PASS. (Requires `t.catLabels`, `t.statusCompleted`, `t.statusInProgress` present in `ui.js` — see Appendix A.1.)

- [ ] **Step 10: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): shared components (cards, cover, cta, lightbox, button)"
```

---

### Task 13: Home page

**Files:**
- Modify: `frontend/src/pages/Home.jsx`

**Interfaces:**
- Consumes: `api.getServices`, `api.getProjects`, `useLang`, `ServiceCard`, `ProjectCard`, `CTASection`, `Button`, `SectionHeader`.

- [ ] **Step 1: Implement `Home.jsx`**

```jsx
import { useEffect, useState } from 'react'
import { api } from '../lib/api'
import { useLang } from '../i18n/LanguageContext'
import Button from '../components/Button'
import SectionHeader from '../components/SectionHeader'
import ServiceCard from '../components/ServiceCard'
import ProjectCard from '../components/ProjectCard'
import CTASection from '../components/CTASection'

export default function Home() {
  const { t } = useLang()
  const [services, setServices] = useState([])
  const [featured, setFeatured] = useState([])

  useEffect(() => {
    api.getServices().then((s) => setServices(s.slice(0, 3))).catch(() => {})
    api.getProjects().then((p) => setFeatured(p.slice(0, 3))).catch(() => {})
  }, [])

  return (
    <div className="view-enter">
      {/* HERO */}
      <section data-hero className="mx-auto grid max-w-site items-center gap-10 px-[26px] pb-[70px] pt-[84px]" style={{ gridTemplateColumns: '1.1fr .9fr' }}>
        <div>
          <div className="mb-6 inline-flex items-center gap-2.5 rounded-full border px-[15px] py-[7px] text-[13px] text-soft" style={{ borderColor: 'rgba(150,120,190,.4)' }}>
            <span className="h-[7px] w-[7px] rounded-full" style={{ background: '#9678BE', boxShadow: '0 0 10px #9678BE' }} />
            {t.heroBadge}
          </div>
          <h1 className="mb-5 text-[56px] font-extrabold leading-[1.12]">{t.heroT1} <span className="text-accent-light">{t.heroAccent}</span></h1>
          <p className="mb-8 max-w-[500px] text-[18px] leading-[1.8] text-muted">{t.heroSub}</p>
          <div className="flex flex-wrap gap-3.5">
            <Button to="/contact">{t.heroCta1}</Button>
            <Button to="/portfolio" variant="outline">{t.heroCta2}</Button>
          </div>
        </div>
        <div className="relative flex min-h-[320px] items-center justify-center">
          <div className="absolute h-[300px] w-[300px] rounded-full" style={{ background: 'radial-gradient(circle,rgba(107,78,142,.4),transparent 68%)' }} />
          <div className="absolute h-[330px] w-[330px] rounded-full border border-dashed" style={{ borderColor: 'rgba(150,120,190,.25)', animation: 'ngpRot 44s linear infinite' }} />
          <img src="/assets/ngp-mark-white.png" alt="NGP" className="relative w-[170px]" style={{ animation: 'ngpFloat 6s ease-in-out infinite', filter: 'drop-shadow(0 0 28px rgba(150,120,190,.5))' }} />
        </div>
      </section>

      {/* INTRO */}
      <section className="mx-auto max-w-[1000px] px-[26px] pb-[70px] pt-[30px] text-center">
        <p className="text-[22px] font-medium leading-[1.9]" style={{ color: '#D8CEE6' }}>{t.intro}</p>
      </section>

      {/* STATS */}
      <section className="mx-auto max-w-site px-[26px] pb-20">
        <div data-grid4 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(4,1fr)' }}>
          {t.stats.map((s, i) => (
            <div key={i} className="rounded-card border border-[var(--border)] bg-[var(--card-bg)] px-[22px] py-7 text-center">
              <div className="font-poppins text-[42px] font-bold text-accent-light">{s.n}</div>
              <div className="mt-1 text-[14.5px] text-muted">{s.l}</div>
            </div>
          ))}
        </div>
      </section>

      {/* SERVICES PREVIEW */}
      <section className="mx-auto max-w-site px-[26px] pb-20">
        <SectionHeader kicker={t.servicesKick} title={t.servicesTitle} />
        <div data-grid3 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
          {services.map((s) => <ServiceCard key={s.id} service={s} />)}
        </div>
        <div className="mt-[30px] text-center">
          <a href="/services" className="font-semibold text-accent-light">{t.servicesAll}</a>
        </div>
      </section>

      {/* FEATURED PROJECTS */}
      <section className="mx-auto max-w-site px-[26px] pb-[90px]">
        <SectionHeader kicker={t.featuredKick} title={t.featuredTitle} />
        <div data-grid3 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
          {featured.map((p) => <ProjectCard key={p.id} project={p} />)}
        </div>
      </section>

      <CTASection />
    </div>
  )
}
```

(Note: the "View all services" uses a plain `<a>` for full-anchor styling parity; switch to `<Link>` if preferred. Add responsive grid collapse rules — see Step 2.)

- [ ] **Step 2: Add responsive grid rules** to `index.css`:

```css
@media (max-width:860px){
  [data-hero],[data-grid4],[data-grid2]{grid-template-columns:1fr!important}
  [data-grid3]{grid-template-columns:1fr 1fr!important}
  [data-detail]{grid-template-columns:1fr!important}
}
@media (max-width:560px){ [data-grid3]{grid-template-columns:1fr!important} }
```

- [ ] **Step 3: Verify**

Run backend (`php artisan serve`) + frontend (`npm run dev`); open `/`.
Expected: hero (floating mark + rotating ring), intro, 4 stats, 3 service cards (loaded from API), 3 featured project cards, CTA. Toggle language flips all copy + dir. Stop servers.

- [ ] **Step 4: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): home page"
```

---

### Task 14: Services page

**Files:**
- Modify: `frontend/src/pages/Services.jsx`

**Interfaces:**
- Consumes: `api.getServices`, `SectionHeader`, `ServiceCard`, `useLang`.

- [ ] **Step 1: Implement `Services.jsx`**

```jsx
import { useEffect, useState } from 'react'
import { api } from '../lib/api'
import { useLang } from '../i18n/LanguageContext'
import SectionHeader from '../components/SectionHeader'
import ServiceCard from '../components/ServiceCard'

export default function Services() {
  const { t } = useLang()
  const [services, setServices] = useState([])
  useEffect(() => { api.getServices().then(setServices).catch(() => {}) }, [])

  return (
    <div className="view-enter mx-auto max-w-site px-[26px] pb-[90px] pt-[70px]">
      <SectionHeader as="h1" kicker={t.servicesKick} title={t.servicesTitle} sub={t.servicesSub} />
      <div data-grid3 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
        {services.map((s) => <ServiceCard key={s.id} service={s} />)}
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Verify** `/services` shows 7 cards each with 3-feature checklist. 

- [ ] **Step 3: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): services page"
```

---

### Task 15: Portfolio page with filter

**Files:**
- Modify: `frontend/src/pages/Portfolio.jsx`
- Create: `frontend/src/components/FilterPills.jsx`

**Interfaces:**
- Consumes: `api.getProjects`, `ProjectCard`, `SectionHeader`, `useLang`.
- Produces: `<FilterPills active onSelect />` driven by `t.cats` (array of `{ v, l }`).

- [ ] **Step 1: Write `FilterPills.jsx`**

```jsx
import { useLang } from '../i18n/LanguageContext'

export default function FilterPills({ active, onSelect }) {
  const { t } = useLang()
  return (
    <div className="mb-[34px] flex flex-wrap justify-center gap-2.5">
      {t.cats.map((c) => {
        const on = active === c.v
        return (
          <span key={c.v} onClick={() => onSelect(c.v)}
            className={`pill cursor-pointer rounded-full border px-5 py-2.5 text-[14px] ${on ? 'pill-on' : 'border-white/15 bg-white/[.03] text-soft'}`}>
            {c.l}
          </span>
        )
      })}
    </div>
  )
}
```

Add pill hover/active styles to `index.css`:

```css
.pill{transition:background .25s,border-color .25s,transform .2s}
.pill:hover{background:rgba(107,78,142,.3)!important;border-color:#9678BE!important}
.pill-on{background:#6B4E8E!important;border-color:#6B4E8E!important;color:#fff!important}
```

- [ ] **Step 2: Implement `Portfolio.jsx`** (client-side filter on the full list)

```jsx
import { useEffect, useMemo, useState } from 'react'
import { api } from '../lib/api'
import { useLang } from '../i18n/LanguageContext'
import SectionHeader from '../components/SectionHeader'
import FilterPills from '../components/FilterPills'
import ProjectCard from '../components/ProjectCard'

export default function Portfolio() {
  const { t } = useLang()
  const [projects, setProjects] = useState([])
  const [cat, setCat] = useState('all')
  useEffect(() => { api.getProjects().then(setProjects).catch(() => {}) }, [])

  const filtered = useMemo(
    () => (cat === 'all' ? projects : projects.filter((p) => p.category === cat)),
    [projects, cat],
  )

  return (
    <div className="view-enter mx-auto max-w-site px-[26px] pb-[90px] pt-[70px]">
      <SectionHeader as="h1" kicker={t.featuredKick} title={t.portfolioTitle} sub={t.portfolioSub} />
      <FilterPills active={cat} onSelect={setCat} />
      <div data-grid3 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
        {filtered.map((p) => <ProjectCard key={p.id} project={p} />)}
      </div>
    </div>
  )
}
```

- [ ] **Step 3: Verify** `/portfolio`: 6 cards; clicking pills filters (Web→2, Mobile→1, etc.); active pill solid accent; cards link to detail.

- [ ] **Step 4: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): portfolio page with client-side filtering"
```

---

### Task 16: Project Detail page

**Files:**
- Modify: `frontend/src/pages/ProjectDetail.jsx`

**Interfaces:**
- Consumes: `api.getProject(slug)`, `useLang`, `ProjectCover`, `TeamCard`, `Lightbox`, `Icon`, `visuals.galleryBgs`.

- [ ] **Step 1: Implement `ProjectDetail.jsx`**

```jsx
import { useEffect, useState } from 'react'
import { Link, useParams } from 'react-router-dom'
import { api } from '../lib/api'
import { useLang } from '../i18n/LanguageContext'
import ProjectCover from '../components/ProjectCover'
import TeamCard from '../components/TeamCard'
import Lightbox from '../components/Lightbox'
import Icon from '../components/Icon'
import { galleryBgs } from '../lib/visuals'

export default function ProjectDetail() {
  const { slug } = useParams()
  const { t, pick, isAr } = useLang()
  const [project, setProject] = useState(null)
  const [lb, setLb] = useState(null)

  useEffect(() => { setProject(null); api.getProject(slug).then(setProject).catch(() => setProject(false)) }, [slug])

  if (project === false) return <div className="mx-auto max-w-narrow px-[26px] py-24 text-center text-muted">{isAr ? 'المشروع غير موجود' : 'Project not found'}</div>
  if (!project) return <div className="mx-auto max-w-narrow px-[26px] py-24 text-center text-muted">…</div>

  const bgs = galleryBgs()
  const realGallery = project.gallery && project.gallery.length > 0
  const tiles = realGallery
    ? project.gallery.map((src, i) => ({ src, label: `${t.imgLabel} ${i + 1}`, bg: bgs[i % bgs.length] }))
    : [0, 1, 2, 3].map((i) => ({ src: null, label: `${t.imgLabel} ${i + 1}`, bg: bgs[i % bgs.length] }))
  const statusLabel = project.status === 'completed' ? t.statusCompleted : t.statusInProgress

  return (
    <div className="view-enter mx-auto max-w-narrow px-[26px] pb-[90px] pt-10">
      <Link to="/portfolio" className="mb-6 inline-flex items-center gap-2 text-[14px] text-accent-light">{t.dBack}</Link>

      <div className="mb-2 flex flex-wrap items-center gap-3.5">
        <div className="font-mono text-[13px] text-accent-light">{t.catLabels[project.category]}</div>
        <span style={{ color: '#6B5A80' }}>·</span>
        <span className="text-[14px] text-muted">{project.client}</span>
        <span style={{ color: '#6B5A80' }}>·</span>
        <span className="text-[14px] text-muted">{project.year}</span>
        <span className="rounded-full px-3 py-[3px] text-[12px]" style={{ background: 'rgba(107,78,142,.3)', border: '1px solid rgba(150,120,190,.4)', color: '#D8CEE6' }}>{statusLabel}</span>
      </div>
      <h1 className="mb-6 text-[40px] font-extrabold">{pick(project, 'name')}</h1>

      <div className="mb-10">
        <ProjectCover project={project} height={340} rounded />
      </div>

      <div className="mb-[46px]">
        <h2 className="mb-3.5 text-[24px] font-bold">{t.dAbout}</h2>
        <p className="text-[16.5px] leading-[1.9] text-soft">{pick(project, 'description')}</p>
      </div>

      {/* GALLERY */}
      <div className="mb-[46px]">
        <h2 className="mb-[18px] text-[24px] font-bold">{t.dGallery}</h2>
        <div data-grid3 className="grid gap-3.5" style={{ gridTemplateColumns: 'repeat(3,1fr)' }}>
          {tiles.map((g, i) => (
            <div key={i} onClick={() => setLb(i)} className="relative flex cursor-pointer items-center justify-center overflow-hidden rounded-xl border border-[var(--border)]"
              style={{ aspectRatio: '4/3', background: g.src ? `center/cover no-repeat url(${g.src})` : g.bg }}>
              {!g.src && <><div className="absolute inset-0" style={{ background: 'repeating-linear-gradient(45deg,transparent 0 10px,rgba(0,0,0,.1) 10px 20px)' }} /><span className="relative font-mono text-[12px] text-white/70">{g.label}</span></>}
            </div>
          ))}
        </div>
      </div>

      {/* VIDEO */}
      <div className="mb-[46px]">
        <h2 className="mb-[18px] text-[24px] font-bold">{t.dVideo}</h2>
        {project.video_url ? (
          <div className="overflow-hidden rounded-2xl border border-[var(--border)]" style={{ aspectRatio: '16/9' }}>
            <iframe className="h-full w-full" src={project.video_url} title="project video" allowFullScreen />
          </div>
        ) : (
          <div className="relative flex items-center justify-center overflow-hidden rounded-2xl border border-[var(--border)]" style={{ aspectRatio: '16/9', background: 'radial-gradient(circle at 50% 45%,#2A1A3C,#150B20)' }}>
            <div className="absolute inset-0" style={{ background: 'repeating-linear-gradient(45deg,transparent 0 18px,rgba(255,255,255,.02) 18px 36px)' }} />
            <div className="relative flex flex-col items-center gap-4">
              <div className="flex h-[78px] w-[78px] items-center justify-center rounded-full" style={{ background: '#6B4E8E', boxShadow: '0 14px 36px -8px rgba(107,78,142,.7)' }}>
                <Icon path='<path d="M8 5v14l11-7z"/>' size={30} fill="#fff" stroke="none" />
              </div>
              <span className="font-mono text-[12px] text-muted">{t.dVideoNote}</span>
            </div>
          </div>
        )}
      </div>

      {/* TEAM */}
      <div className="mb-[46px]">
        <h2 className="mb-[18px] text-[24px] font-bold">{t.dTeam}</h2>
        <div data-grid2 className="grid gap-[18px]" style={{ gridTemplateColumns: 'repeat(2,1fr)' }}>
          {project.team.map((m, i) => <TeamCard key={i} member={m} />)}
        </div>
      </div>

      {/* LINKS */}
      {project.links.length > 0 && (
        <div>
          <h2 className="mb-[18px] text-[24px] font-bold">{t.dLinks}</h2>
          <div className="flex flex-wrap gap-3">
            {project.links.map((l, i) => (
              <a key={i} href={l.url} target="_blank" rel="noreferrer"
                className="glink inline-flex items-center gap-2.5 rounded-xl border border-white/[.14] bg-white/[.03] px-5 py-2.5 text-[14px] text-[#D8CEE6]">
                <Icon path='<path d="M7 17 17 7M9 7h8v8"/>' size={16} stroke="#9678BE" />
                {t.socialMeta[l.type] || l.type}
              </a>
            ))}
          </div>
        </div>
      )}

      {lb !== null && <Lightbox bg={tiles[lb].bg} label={tiles[lb].label} onClose={() => setLb(null)} />}
    </div>
  )
}
```

Add `.glink` hover to `index.css`:

```css
.glink{transition:transform .25s,background .25s}
.glink:hover{transform:scale(1.04)}
```

- [ ] **Step 2: Verify** open a project from `/portfolio`: meta row, cover, about, gallery (click → lightbox, click backdrop/✕ → close), video placeholder, team cards with initials + tasks, link pills open new tab. Switch language updates copy.

- [ ] **Step 3: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): project detail page with gallery lightbox, team, links"
```

---

### Task 17: About page

**Files:**
- Modify: `frontend/src/pages/About.jsx`

**Interfaces:**
- Consumes: `useLang`, `Icon`, `iconPaths`.

- [ ] **Step 1: Implement `About.jsx`**

```jsx
import { useLang } from '../i18n/LanguageContext'
import Icon from '../components/Icon'
import { iconPaths } from '../lib/visuals'

export default function About() {
  const { t } = useLang()
  return (
    <div className="view-enter mx-auto max-w-narrow px-[26px] pb-[90px] pt-[70px]">
      <div className="mb-[50px] text-center">
        <div className="mb-2.5 font-mono text-[13px] text-accent-light">// {t.navAbout}</div>
        <h1 className="mb-[18px] text-[44px] font-extrabold">{t.aboutTitle}</h1>
        <p className="mx-auto max-w-[720px] text-[17px] leading-[1.9] text-soft">{t.aboutStory}</p>
      </div>

      <div data-grid2 className="mb-[18px] grid gap-[18px]" style={{ gridTemplateColumns: '1fr 1fr' }}>
        {[['visionT', 'vision'], ['missionT', 'mission']].map(([tk, bk]) => (
          <div key={tk} className="rounded-card border border-[var(--border-accent)] p-8" style={{ background: 'linear-gradient(135deg,rgba(107,78,142,.2),rgba(48,29,61,.3))' }}>
            <h3 className="mb-2.5 text-[20px] font-bold text-accent-lighter">{t[tk]}</h3>
            <p className="text-[15.5px] leading-[1.8] text-soft">{t[bk]}</p>
          </div>
        ))}
      </div>

      <div className="my-[46px]">
        <h2 className="mb-7 text-center text-[28px] font-bold">{t.valuesT}</h2>
        <div data-grid4 className="grid gap-4" style={{ gridTemplateColumns: 'repeat(4,1fr)' }}>
          {t.values.map((v) => (
            <div key={v.key} className="rounded-card border border-[var(--border)] bg-[var(--card-bg)] px-[18px] py-7 text-center">
              <div className="mx-auto mb-3.5 flex h-[46px] w-[46px] items-center justify-center rounded-xl text-white" style={{ background: 'linear-gradient(135deg,#6B4E8E,#9678BE)' }}>
                <Icon path={iconPaths[v.key]} size={22} stroke="#fff" />
              </div>
              <div className="text-[16px] font-semibold">{v.t}</div>
            </div>
          ))}
        </div>
      </div>

      <div className="mt-[46px]">
        <h2 className="mb-7 text-center text-[28px] font-bold">{t.whyT}</h2>
        <div data-grid2 className="grid gap-4" style={{ gridTemplateColumns: '1fr 1fr' }}>
          {t.whyus.map((w, i) => (
            <div key={i} className="flex items-start gap-3.5 rounded-[14px] border border-[var(--border)] bg-white/[.02] p-[22px]">
              <div className="flex h-[34px] w-[34px] flex-none items-center justify-center rounded-[10px]" style={{ background: 'linear-gradient(135deg,#6B4E8E,#9678BE)' }}>
                <Icon path='<polyline points="20 6 9 17 4 12"/>' size={17} stroke="#fff" strokeWidth={3} />
              </div>
              <div>
                <div className="mb-1 text-[16px] font-semibold">{w.t}</div>
                <div className="text-[14px] leading-[1.6] text-muted">{w.d}</div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Verify** `/about`: story, Vision/Mission panels, 4 value tiles with icons, 4 why-us items. Language toggle works.

- [ ] **Step 3: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): about page"
```

---

### Task 18: Contact page + form submission

**Files:**
- Modify: `frontend/src/pages/Contact.jsx`

**Interfaces:**
- Consumes: `api.postContact`, `useLang`, `Icon`.

- [ ] **Step 1: Implement `Contact.jsx`**

```jsx
import { useState } from 'react'
import { api } from '../lib/api'
import { useLang } from '../i18n/LanguageContext'
import Icon from '../components/Icon'

const inputCls = 'rounded-[11px] border border-white/[.14] px-4 py-3.5 text-[14.5px] text-white outline-none'
const inputStyle = { background: 'rgba(26,15,38,.6)' }

export default function Contact() {
  const { t } = useLang()
  const [form, setForm] = useState({ name: '', phone: '', email: '', message: '' })
  const [sent, setSent] = useState(false)
  const [busy, setBusy] = useState(false)

  const set = (k) => (e) => setForm((f) => ({ ...f, [k]: e.target.value }))

  const onSubmit = async (e) => {
    e.preventDefault()
    setBusy(true)
    try {
      await api.postContact(form)
      setSent(true)
      setForm({ name: '', phone: '', email: '', message: '' })
      setTimeout(() => setSent(false), 2600)
    } catch { /* keep form */ } finally { setBusy(false) }
  }

  return (
    <div className="view-enter mx-auto max-w-[1100px] px-[26px] pb-[90px] pt-[70px]">
      <div className="mb-[50px] text-center">
        <div className="mb-2.5 font-mono text-[13px] text-accent-light">// {t.navContact}</div>
        <h1 className="mb-3.5 text-[44px] font-extrabold">{t.contactTitle}</h1>
        <p className="mx-auto max-w-[540px] text-[17px] text-muted">{t.contactSub}</p>
      </div>

      <div data-grid2 className="grid gap-6" style={{ gridTemplateColumns: '.85fr 1.15fr' }}>
        <div className="flex flex-col gap-4">
          <div className="flex items-center gap-3 rounded-[14px] border border-[var(--border)] bg-[var(--card-bg)] p-[18px]">
            <div className="flex h-[42px] w-[42px] items-center justify-center rounded-[11px]" style={{ background: 'rgba(107,78,142,.3)' }}>
              <Icon path='<rect x="2" y="4" width="20" height="16" rx="3"/><path d="m2 7 10 6 10-6"/>' size={19} stroke="#9678BE" />
            </div>
            <div><div className="text-[12px] text-faint">{t.cEmail}</div><div className="text-[14.5px]" dir="ltr">info@ngptechworld.com</div></div>
          </div>
          <div className="flex items-center gap-3 rounded-[14px] border border-[var(--border)] bg-[var(--card-bg)] p-[18px]">
            <div className="flex h-[42px] w-[42px] items-center justify-center rounded-[11px]" style={{ background: 'rgba(107,78,142,.3)' }}>
              <Icon path='<path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3-8.6A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1 1 .4 1.9.7 2.8a2 2 0 0 1-.5 2.1L8.1 9.9a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.5c.9.3 1.8.6 2.8.7a2 2 0 0 1 1.7 2z"/>' size={19} stroke="#9678BE" />
            </div>
            <div><div className="text-[12px] text-faint">{t.cPhone}</div><div className="text-[14.5px]" dir="ltr">+963 11 234 5678</div></div>
          </div>
          <div className="rounded-[14px] border border-[var(--border)] bg-[var(--card-bg)] p-[18px]">
            <div className="mb-3 text-[12px] text-faint">{t.cFollow}</div>
            <div className="flex flex-wrap gap-2.5">
              {t.companySocials.map((s) => (
                <a key={s.label} href={s.url} target="_blank" rel="noreferrer" className="glink rounded-full border border-white/[.14] bg-white/[.03] px-4 py-2 text-[13px] text-[#D8CEE6]">{s.label}</a>
              ))}
            </div>
          </div>
        </div>

        <form onSubmit={onSubmit} className="flex flex-col gap-3.5 rounded-card border border-[var(--border)] bg-[var(--card-bg)] p-[30px]">
          <div className="grid gap-3.5" style={{ gridTemplateColumns: '1fr 1fr' }}>
            <input required placeholder={t.fName} value={form.name} onChange={set('name')} className={inputCls} style={inputStyle} />
            <input required placeholder={t.fPhone} value={form.phone} onChange={set('phone')} dir="ltr" className={inputCls} style={{ ...inputStyle, textAlign: 'start' }} />
          </div>
          <input required type="email" placeholder={t.fEmail} value={form.email} onChange={set('email')} dir="ltr" className={inputCls} style={{ ...inputStyle, textAlign: 'start' }} />
          <textarea required rows={5} placeholder={t.fMsg} value={form.message} onChange={set('message')} className={`${inputCls} resize-y`} style={inputStyle} />
          <button type="submit" disabled={busy} className="btn-p rounded-[11px] border-none bg-accent py-[15px] text-[15px] font-semibold text-white">
            {sent ? t.sent : t.submit}
          </button>
        </form>
      </div>
    </div>
  )
}
```

- [ ] **Step 2: Verify** `/contact`: info cards + social pills + form. Submitting a valid message shows "تم الإرسال ✓"/"Sent ✓" ~2.6s and resets; a row appears in the `contacts` table (check via `/admin` Contacts or tinker). Stop servers.

- [ ] **Step 3: Commit**

```bash
cd frontend-design && git add -A && git commit -m "feat(frontend): contact page with API submission"
```

---

### Task 19: README, SEO titles, final wiring

**Files:**
- Create: `frontend-design/README.md`
- Create: `frontend/src/components/PageTitle.jsx`
- Modify: each page to set its document title

**Interfaces:**
- Produces: `<PageTitle title />` — sets `document.title` to `"{title} — NGP TechWorld"` on mount.

- [ ] **Step 1: Write `PageTitle.jsx`**

```jsx
import { useEffect } from 'react'
export default function PageTitle({ title }) {
  useEffect(() => { document.title = title ? `${title} — NGP TechWorld` : 'NGP TechWorld' }, [title])
  return null
}
```

- [ ] **Step 2: Add `<PageTitle title={...} />`** as the first child of each page's root div, using the localized page label (e.g. Home → `t.navHome`, Services → `t.servicesTitle`, Portfolio → `t.portfolioTitle`, ProjectDetail → `pick(project,'name')`, About → `t.aboutTitle`, Contact → `t.contactTitle`).

- [ ] **Step 3: Write `frontend-design/README.md`** documenting:
  - Prereqs (PHP 8.2+, Composer, Node 18+, MySQL).
  - Backend setup: `cd backend && composer install && cp .env.example .env && php artisan key:generate && php artisan migrate:fresh --seed && php artisan storage:link && php artisan serve`.
  - Admin login: `admin@ngptechworld.com` / `password` at `/admin`.
  - Frontend setup: `cd frontend && npm install && cp .env.example .env && npm run dev`.
  - Enabling contact email: set `CONTACT_MAIL_ENABLED=true` + SMTP `MAIL_*` in backend `.env`.
  - Note: replace placeholder social/project links and add real images via the admin panel.
  - Production notes: build frontend (`npm run build`), serve `dist/` on a static host; point `VITE_API_BASE_URL` at the deployed API; set `FRONTEND_URL` in backend `.env` for CORS.

- [ ] **Step 4: Run full test suites**

Run (backend): `php artisan test`
Expected: all Feature tests PASS.
Run (frontend): `npm test`
Expected: all Vitest suites PASS.

- [ ] **Step 5: Commit**

```bash
cd frontend-design && git add -A && git commit -m "docs: project README + per-page SEO titles"
```

---

## Appendix A — Frontend content (verbatim)

### A.1 `ui.js` static dictionary

Build `export const ui = { ar: {...}, en: {...} }`. Use these exact values. (Source: prototype content dictionary.)

**Shared keys (both `ar` and `en` objects need every key below):**
`navHome, navServices, navPortfolio, navAbout, navContact, navCta, langBtn, heroBadge, heroT1, heroAccent, heroSub, heroCta1, heroCta2, intro, stats[], servicesKick, servicesTitle, servicesSub, servicesAll, featuredKick, featuredTitle, ctaTitle, ctaSub, ctaBtn, portfolioTitle, portfolioSub, cats[], catLabels{}, statusCompleted, statusInProgress, dBack, dAbout, dGallery, dVideo, dVideoNote, dTeam, dLinks, imgLabel, aboutTitle, aboutStory, visionT, vision, missionT, mission, valuesT, values[], whyT, whyus[], contactTitle, contactSub, cEmail, cPhone, cFollow, fName, fPhone, fEmail, fMsg, submit, sent, footTagline, footQuick, footRights, socialMeta{}, companySocials[]`

**`ar` values:**
```
navHome:'الرئيسية', navServices:'الخدمات', navPortfolio:'معرض الأعمال', navAbout:'من نحن', navContact:'تواصل معنا', navCta:'اطلب خدمة', langBtn:'EN',
heroBadge:'شركة برمجيات وحلول تقنية', heroT1:'نبني', heroAccent:'مستقبلك الرقمي',
heroSub:'في NGP TechWorld نحوّل أفكارك إلى منتجات برمجية متكاملة — مواقع، تطبيقات، وأنظمة ذكية تنقل أعمالك لمستوى آخر.',
heroCta1:'تواصل معنا', heroCta2:'شاهد أعمالنا',
intro:'نحن فريق من المهندسين والمصممين الشغوفين ببناء حلول برمجية تصنع فرقاً حقيقياً. نجمع بين الهندسة الدقيقة والتصميم الجميل لنقدّم تجارب رقمية يحبّها المستخدمون.',
stats:[{n:'240+',l:'مشروع منجز'},{n:'90+',l:'عميل سعيد'},{n:'8+',l:'سنوات خبرة'},{n:'12',l:'دولة'}],
servicesKick:'خدماتنا', servicesTitle:'حلول تقنية متكاملة', servicesSub:'حلول برمجية تغطّي دورة حياة منتجك الرقمي بالكامل.', servicesAll:'عرض كل الخدمات ←',
featuredKick:'أعمالنا', featuredTitle:'مشاريع مختارة',
ctaTitle:'جاهز لتبدأ مشروعك؟', ctaSub:'دعنا نحوّل فكرتك إلى واقع رقمي متكامل.', ctaBtn:'ابدأ الآن',
portfolioTitle:'معرض الأعمال', portfolioSub:'مشاريع أنجزناها لعملاء في قطاعات متنوعة.',
cats:[{v:'all',l:'الكل'},{v:'web',l:'ويب'},{v:'mobile',l:'موبايل'},{v:'ai',l:'ذكاء اصطناعي'},{v:'design',l:'تصميم'},{v:'erp',l:'أنظمة'}],
catLabels:{web:'تطوير ويب',mobile:'تطبيق موبايل',design:'تصميم',ai:'ذكاء اصطناعي',erp:'نظام إداري'},
statusCompleted:'مكتمل', statusInProgress:'جاري',
dBack:'→ العودة لمعرض الأعمال', dAbout:'عن المشروع', dGallery:'معرض الصور', dVideo:'الفيديو التعريفي', dVideoNote:'مشغّل الفيديو — يُربط برابط YouTube/Vimeo', dTeam:'فريق التنفيذ ومهامهم', dLinks:'روابط المشروع', imgLabel:'صورة',
aboutTitle:'قصتنا', aboutStory:'تأسست NGP TechWorld بشغف لبناء حلول برمجية تصنع فرقاً. منذ انطلاقتنا ونحن نرافق الشركات والرواد في رحلتهم الرقمية، من الفكرة الأولى حتى الإطلاق والتوسّع، مقدّمين منتجات تجمع بين الهندسة الدقيقة والتصميم الجميل.',
visionT:'رؤيتنا', vision:'أن نكون الشريك التقني الأول الذي تثق به الشركات لبناء مستقبلها الرقمي في المنطقة.',
missionT:'رسالتنا', mission:'تقديم حلول برمجية مبتكرة وعالية الجودة تساعد عملاءنا على النمو والتميّز في عالم رقمي سريع التغيّر.',
valuesT:'قيمنا', values:[{key:'quality',t:'الجودة'},{key:'innovation',t:'الابتكار'},{key:'commit',t:'الالتزام'},{key:'transparency',t:'الشفافية'}],
whyT:'لماذا تختارنا؟', whyus:[{t:'فريق خبير',d:'مهندسون ومصممون بخبرة في قطاعات متنوعة.'},{t:'تسليم في الوقت',d:'منهجية رشيقة ومواعيد ملتزمة.'},{t:'دعم متواصل',d:'مرافقة ودعم بعد الإطلاق.'},{t:'حلول مخصّصة',d:'نبني ما يناسب أهداف أعمالك تحديداً.'}],
contactTitle:'لنبدأ الحديث', contactSub:'أخبرنا عن مشروعك وسنعود إليك خلال 24 ساعة.', cEmail:'البريد', cPhone:'الهاتف', cFollow:'تابعنا',
fName:'الاسم', fPhone:'رقم الهاتف', fEmail:'البريد الإلكتروني', fMsg:'رسالتك...', submit:'إرسال الرسالة', sent:'تم الإرسال ✓',
footTagline:'شركة برمجيات وحلول تقنية — نبني مستقبلك الرقمي.', footQuick:'روابط سريعة', footRights:'© 2026 NGP TechWorld. جميع الحقوق محفوظة.',
socialMeta:{website:'الموقع',github:'GitHub',behance:'Behance',instagram:'Instagram',facebook:'Facebook',linkedin:'LinkedIn',x:'X',whatsapp:'WhatsApp'},
companySocials:[{label:'Facebook',url:'#'},{label:'Instagram',url:'#'},{label:'LinkedIn',url:'#'},{label:'X',url:'#'},{label:'WhatsApp',url:'#'}],
```

**`en` values:**
```
navHome:'Home', navServices:'Services', navPortfolio:'Portfolio', navAbout:'About', navContact:'Contact', navCta:'Request a service', langBtn:'ع',
heroBadge:'Software & Tech Solutions Studio', heroT1:'We build your', heroAccent:'digital future',
heroSub:'At NGP TechWorld we turn your ideas into complete software products — websites, apps and intelligent systems that take your business to the next level.',
heroCta1:'Contact us', heroCta2:'See our work',
intro:'We are a team of engineers and designers passionate about building software that makes a real difference. We blend precise engineering with beautiful design to deliver digital experiences users love.',
stats:[{n:'240+',l:'Projects delivered'},{n:'90+',l:'Happy clients'},{n:'8+',l:'Years experience'},{n:'12',l:'Countries'}],
servicesKick:'What we do', servicesTitle:'End-to-end tech solutions', servicesSub:"Software solutions covering your product's entire lifecycle.", servicesAll:'View all services →',
featuredKick:'Our work', featuredTitle:'Selected projects',
ctaTitle:'Ready to start your project?', ctaSub:"Let's turn your idea into a complete digital reality.", ctaBtn:'Get started',
portfolioTitle:'Our Work', portfolioSub:'Projects delivered for clients across diverse industries.',
cats:[{v:'all',l:'All'},{v:'web',l:'Web'},{v:'mobile',l:'Mobile'},{v:'ai',l:'AI'},{v:'design',l:'Design'},{v:'erp',l:'Systems'}],
catLabels:{web:'Web Development',mobile:'Mobile App',design:'Design',ai:'AI',erp:'ERP System'},
statusCompleted:'Completed', statusInProgress:'In progress',
dBack:'← Back to portfolio', dAbout:'About the project', dGallery:'Gallery', dVideo:'Project video', dVideoNote:'Video player — connect a YouTube/Vimeo link', dTeam:'Team & their tasks', dLinks:'Project links', imgLabel:'Image',
aboutTitle:'Our Story', aboutStory:'NGP TechWorld was founded with a passion for building software that makes a difference. Since day one we have accompanied companies and founders on their digital journey — from the first idea to launch and scale — delivering products that blend precise engineering with beautiful design.',
visionT:'Our Vision', vision:'To be the first technology partner companies trust to build their digital future in the region.',
missionT:'Our Mission', mission:'To deliver innovative, high-quality software solutions that help our clients grow and excel in a fast-changing digital world.',
valuesT:'Our Values', values:[{key:'quality',t:'Quality'},{key:'innovation',t:'Innovation'},{key:'commit',t:'Commitment'},{key:'transparency',t:'Transparency'}],
whyT:'Why choose us?', whyus:[{t:'Expert team',d:'Engineers and designers experienced across industries.'},{t:'On-time delivery',d:'Agile process, committed deadlines.'},{t:'Ongoing support',d:'Support and growth after launch.'},{t:'Custom solutions',d:'We build exactly what fits your business goals.'}],
contactTitle:"Let's talk", contactSub:"Tell us about your project and we'll get back within 24 hours.", cEmail:'Email', cPhone:'Phone', cFollow:'Follow us',
fName:'Name', fPhone:'Phone number', fEmail:'Email', fMsg:'Your message...', submit:'Send message', sent:'Sent ✓',
footTagline:'Software & tech solutions studio — building your digital future.', footQuick:'Quick links', footRights:'© 2026 NGP TechWorld. All rights reserved.',
socialMeta:{website:'Website',github:'GitHub',behance:'Behance',instagram:'Instagram',facebook:'Facebook',linkedin:'LinkedIn',x:'X',whatsapp:'WhatsApp'},
companySocials:[{label:'Facebook',url:'#'},{label:'Instagram',url:'#'},{label:'LinkedIn',url:'#'},{label:'X',url:'#'},{label:'WhatsApp',url:'#'}],
```

### A.2 `iconPaths` (inner SVG markup, verbatim)

```js
export const iconPaths = {
  web: '<polyline points="8 7 4 12 8 17"/><polyline points="16 7 20 12 16 17"/><line x1="13" y1="5" x2="11" y2="19"/>',
  mobile: '<rect x="6" y="2" width="12" height="20" rx="3"/><line x1="11" y1="18" x2="13" y2="18"/>',
  design: '<path d="m12 19 7-7 3 3-7 7-3-3z"/><path d="m18 13-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"/><path d="M2 2 9.5 9.5"/><circle cx="11" cy="11" r="2"/>',
  erp: '<ellipse cx="12" cy="5" rx="8" ry="3"/><path d="M4 5v6c0 1.7 3.6 3 8 3s8-1.3 8-3V5"/><path d="M4 11v6c0 1.7 3.6 3 8 3s8-1.3 8-3v-6"/>',
  cloud: '<path d="M17.5 19a4.5 4.5 0 0 0 .5-9 6 6 0 0 0-11.6-1.5A4 4 0 0 0 6.5 19z"/>',
  ai: '<rect x="7" y="7" width="10" height="10" rx="2"/><path d="M9 2v3M15 2v3M9 19v3M15 19v3M2 9h3M2 15h3M19 9h3M19 15h3"/>',
  support: '<path d="M14.7 6.3a4 4 0 0 0-5.6 5.6l-6.4 6.4a2 2 0 1 0 2.8 2.8l6.4-6.4a4 4 0 0 0 5.6-5.6l-2.6 2.6-2.1-2.1z"/>',
  quality: '<path d="M12 2 15 8l7 1-5 5 1 7-6-3-6 3 1-7-5-5 7-1z"/>',
  innovation: '<path d="M9 18h6M10 22h4M12 2a7 7 0 0 0-4 12.7c.6.5 1 1.3 1 2.1h6c0-.8.4-1.6 1-2.1A7 7 0 0 0 12 2z"/>',
  commit: '<path d="M20 6 9 17l-5-5"/>',
  transparency: '<circle cx="12" cy="12" r="3"/><path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7z"/>',
}
```

---

## Appendix B — Backend seed data (`SeedData.php`, verbatim)

### B.1 `SeedData::services()` — 7 rows

Each row maps to: `icon_key`, `title_ar`, `title_en`, `description_ar`, `description_en`, `features_ar` (array), `features_en` (array).

| icon_key | title_ar | title_en | description_ar | description_en | features_ar | features_en |
|---|---|---|---|---|---|---|
| web | تطوير تطبيقات الويب | Web Development | مواقع وتطبيقات ويب سريعة وآمنة بأحدث التقنيات. | Fast, secure web apps and sites built with modern tech. | أداء وسرعة عالية / تصميم متجاوب / لوحات تحكم | High performance / Responsive design / Dashboards |
| mobile | تطبيقات الموبايل | Mobile Apps | تطبيقات iOS و Android أصلية وهجينة بتجربة سلسة. | Native and hybrid iOS & Android apps with a seamless UX. | iOS و Android / تجربة سلسة / إشعارات فورية | iOS & Android / Seamless UX / Push notifications |
| design | تصميم UI/UX | UI/UX Design | تصاميم واجهات عصرية تركّز على المستخدم وتزيد التحويلات. | Modern, user-centered interfaces that boost conversions. | أبحاث المستخدم / نماذج تفاعلية / أنظمة تصميم | User research / Interactive prototypes / Design systems |
| erp | أنظمة ERP / CRM | ERP / CRM Systems | أنظمة إدارة موارد وعلاقات عملاء تؤتمت عملياتك. | Resource & customer management systems that automate operations. | أتمتة العمليات / تقارير ذكية / تكامل الأقسام | Process automation / Smart reports / Department integration |
| cloud | الحلول السحابية | Cloud Solutions | بنية تحتية سحابية مرنة مع أتمتة النشر والمراقبة. | Flexible cloud infrastructure with automated deployment & monitoring. | استضافة مرنة / أمان عالٍ / نسخ احتياطي | Flexible hosting / High security / Backups |
| ai | الذكاء الاصطناعي والأتمتة | AI & Automation | حلول ذكاء اصطناعي ونماذج تنبؤية ومساعدات محادثة. | AI solutions, predictive models and conversational assistants. | نماذج تنبؤية / مساعدات محادثة / أتمتة المهام | Predictive models / Chat assistants / Task automation |
| support | الدعم الفني والصيانة | Support & Maintenance | دعم متواصل وصيانة دورية تضمن استمرارية أنظمتك. | Ongoing support and regular maintenance keep your systems running. | دعم 24/7 / تحديثات دورية / مراقبة مستمرة | 24/7 support / Regular updates / Continuous monitoring |

(`features_*` cells are slash-separated; store as a 3-element array.)

### B.2 `SeedData::projects()` — 6 rows

Each row maps to: `slug`, `category`, `client`, `year`, `status` (`completed`|`in_progress`), `featured` (bool), `name_ar/en`, `short_ar/en`, `description_ar/en`, plus nested `team` (array of `{name, role_ar, role_en, tasks_ar[], tasks_en[]}`) and `links` (array of `{type, url}`). `gallery`, `video_url`, `cover_image` are left null (placeholders render). Slugs are fixed as below.

**P1** — slug `e-learning-platform`, category `web`, client `أكاديمية المعرفة`/`Knowledge Academy`, year 2024, status `completed`, featured `true`
- name: `منصة تعليم إلكتروني` / `E-Learning Platform`
- short: `منصة متكاملة للدورات والاختبارات أونلاين.` / `A full platform for online courses & exams.`
- description AR: `منصة تعليمية متكاملة تتيح إنشاء الدورات وإدارة الطلاب والاختبارات والشهادات، مع لوحة تحكم للمدرّبين ونظام دفع إلكتروني. واجهنا تحدّيات في توسّع البث المباشر وحلّيناها ببنية سحابية مرنة.`
- description EN: `A complete learning platform for creating courses, managing students, exams and certificates, with an instructor dashboard and online payments. We solved live-streaming scaling challenges with a flexible cloud architecture.`
- team: [ {name `كريم سالم`/`Karim Salem`*, role `قائد الهندسة`/`Head of Engineering`, tasks_ar `['بناء الواجهة الخلفية والـ API','تكامل بوابة الدفع']`, tasks_en `['Built the backend & API','Payment gateway integration']`}, {name `لين حداد`/`Leen Haddad`*, role `مصممة UI/UX`/`UI/UX Designer`, tasks_ar `['تصميم تجربة المستخدم','نظام التصميم']`, tasks_en `['User experience design','Design system']`} ]
- links: `[{type:'website',url:'#'},{type:'github',url:'#'}]`

**P2** — slug `food-delivery-app`, category `mobile`, client `سريع للتوصيل`/`Saree Delivery`, year 2023, status `completed`, featured `true`
- name: `تطبيق توصيل طلبات` / `Food Delivery App`
- short: `تطبيق توصيل مع تتبّع لحظي للطلبات.` / `A delivery app with real-time order tracking.`
- description AR: `تطبيق موبايل لطلب وتوصيل الطعام مع تتبّع لحظي للسائق، إشعارات فورية، ودفع إلكتروني. صُمّم لتجربة سريعة وسلسة على iOS و Android.`
- description EN: `A mobile app for ordering and delivering food with real-time driver tracking, push notifications and online payment. Designed for a fast, smooth experience on iOS & Android.`
- team: [ {name `ياسر فهد`/`Yaser Fahad`, role `مطوّر موبايل`/`Mobile Developer`, tasks_ar `['تطوير تطبيق Flutter','تكامل الخرائط والتتبّع']`, tasks_en `['Built the Flutter app','Maps & tracking integration']`}, {name `نور الغانم`/`Noor Al-Ghanem`, role `مديرة المنتج`/`Product Manager`, tasks_ar `['تحديد المتطلبات','اختبار التجربة']`, tasks_en `['Defined requirements','UX testing']`} ]
- links: `[{type:'website',url:'#'},{type:'instagram',url:'#'}]`

**P3** — slug `warehouse-management-system`, category `erp`, client `مجموعة الإمداد`/`Supply Group`, year 2024, status `completed`, featured `true`
- name: `نظام إدارة مستودعات` / `Warehouse Management System`
- short: `نظام ERP لإدارة المخزون والشحن.` / `An ERP for inventory & shipping.`
- description AR: `نظام إداري متكامل لإدارة المستودعات والمخزون والشحنات مع تقارير لحظية وربط بالباركود. وفّر على العميل ساعات عمل يومية عبر الأتمتة.`
- description EN: `A complete system for managing warehouses, inventory and shipments with real-time reports and barcode integration. Saved the client hours of daily work through automation.`
- team: [ {name `كريم سالم`/`Karim Salem`, role `مهندس أنظمة`/`Systems Engineer`, tasks_ar `['تصميم قاعدة البيانات','وحدات المخزون والتقارير']`, tasks_en `['Database design','Inventory & reporting modules']`}, {name `سامر درويش`/`Samer Darwish`, role `محلل أعمال`/`Business Analyst`, tasks_ar `['تحليل العمليات','اختبار القبول']`, tasks_en `['Process analysis','Acceptance testing']`} ]
- links: `[{type:'website',url:'#'}]`

**P4** — slug `smart-chat-assistant`, category `ai`, client `بنك المستقبل`/`Future Bank`, year 2025, status `in_progress`, featured `false`
- name: `مساعد دردشة ذكي` / `Smart Chat Assistant`
- short: `روبوت محادثة ذكي لخدمة العملاء.` / `An intelligent chatbot for customer service.`
- description AR: `مساعد محادثة مبني على نماذج لغوية يجيب عن استفسارات العملاء ويؤتمت المهام المتكررة، مدمج مع أنظمة البنك الداخلية. المشروع في مرحلة التطوير النشط.`
- description EN: `A conversational assistant built on language models that answers customer queries and automates repetitive tasks, integrated with the bank's internal systems. The project is in active development.`
- team: [ {name `ياسر فهد`/`Yaser Fahad`, role `خبير ذكاء اصطناعي`/`AI Specialist`, tasks_ar `['تدريب النماذج','هندسة الأوامر']`, tasks_en `['Model training','Prompt engineering']`}, {name `لين حداد`/`Leen Haddad`, role `مصممة محادثة`/`Conversation Designer`, tasks_ar `['تصميم تدفّق المحادثة']`, tasks_en `['Conversation flow design']`} ]
- links: `[{type:'website',url:'#'},{type:'github',url:'#'}]`

**P5** — slug `fashion-ecommerce-store`, category `web`, client `دار الأناقة`/`Elegance House`, year 2023, status `completed`, featured `false`
- name: `متجر أزياء إلكتروني` / `Fashion E-Commerce Store`
- short: `متجر إلكتروني متكامل مع بوابات دفع.` / `A complete online store with payment gateways.`
- description AR: `متجر إلكتروني للأزياء مع إدارة منتجات ومخزون وبوابات دفع وتحليلات مبيعات. تصميم أنيق متجاوب يركّز على تجربة الشراء.`
- description EN: `A fashion e-commerce store with product & inventory management, payment gateways and sales analytics. An elegant, responsive design focused on the shopping experience.`
- team: [ {name `لين حداد`/`Leen Haddad`, role `مصممة`/`Designer`, tasks_ar `['الهوية والواجهات']`, tasks_en `['Brand & interfaces']`}, {name `كريم سالم`/`Karim Salem`, role `مطوّر`/`Developer`, tasks_ar `['تطوير المتجر','تكامل الدفع']`, tasks_en `['Store development','Payment integration']`} ]
- links: `[{type:'website',url:'#'},{type:'instagram',url:'#'},{type:'facebook',url:'#'}]`

**P6** — slug `fintech-brand-dashboard`, category `design`, client `فينتك بلس`/`Fintech Plus`, year 2024, status `completed`, featured `false`
- name: `هوية ولوحة تحكم مالية` / `Fintech Brand & Dashboard`
- short: `هوية بصرية ولوحة تحكم لتطبيق مالي.` / `Brand identity & dashboard for a fintech app.`
- description AR: `تصميم الهوية البصرية الكاملة ولوحة تحكم تفاعلية لتطبيق تقني مالي، مع نظام تصميم قابل للتوسّع ومخططات بيانات واضحة.`
- description EN: `A complete brand identity and an interactive dashboard for a fintech application, with a scalable design system and clear data charts.`
- team: [ {name `لين حداد`/`Leen Haddad`, role `قائدة التصميم`/`Design Lead`, tasks_ar `['الهوية البصرية','نظام التصميم']`, tasks_en `['Brand identity','Design system']`}, {name `نور الغانم`/`Noor Al-Ghanem`, role `مديرة المشروع`/`Project Manager`, tasks_ar `['إدارة المشروع','مراجعة الجودة']`, tasks_en `['Project management','QA review']`} ]
- links: `[{type:'website',url:'#'},{type:'behance',url:'#'}]`

(`*` `name` is a single non-localized string in the schema — use the Arabic name as the canonical `name`; the English transliteration is provided for reference if you later localize names.)

---

## Self-Review Notes (addressed)

- **Spec coverage:** Navbar/Footer (T11), Home (T13), Services (T14), Portfolio+filter (T15), Project Detail w/ gallery+lightbox+team+links+video (T16), About (T17), Contact+form (T18), API (T6–T7), DB+models+seed (T3–T5), Filament admin (T8), i18n/RTL (T9), images real+fallback (T6 resource paths, T12 ProjectCover/TeamCard, T8 uploads), SEO titles (T19). All spec sections mapped.
- **Type consistency:** `pick(obj, field)` → `obj[field+'_'+lang]` used consistently; API resource keys (`name_ar`, `short_ar`, `features_ar`, `tasks_ar`, `links[].type`, `team[].role_ar`) match frontend consumers; `status` values `completed`/`in_progress` map to `t.statusCompleted`/`statusInProgress`; category keys `web/mobile/ai/design/erp` consistent across `catLabels`, `coverFor`, enum, and `cats`.
- **Placeholders:** none — all copy/data in Appendix A/B; `#` social URLs are intentional per spec (replaced via admin).
