# CodeGem — Архитектура проекта (полная спецификация)

## 1. Общее описание

CodeGem — модульная система кодогенерации с плагинной архитектурой, построенная на принципах композиции генераторов. Каждый генератор — отдельный пакет, который можно использовать самостоятельно или комбинировать внутри других генераторов.

Ключевые принципы:
- Генератор = пакет (публикуемый или локальный в монорепозитории)
- Композиция вместо наследования — генераторы вызывают друг друга
- Контекстно-зависимый CLI — показывает только релевантные генераторы
- Адаптеры шаблонизаторов — отдельные пакеты, подключаемые в генератор
- Zero vendor lock-in — Turborepo для оркестрации, Changesets для версионирования

## 2. Структура монорепозитория

```
codegem/
├── apps/
│   └── cli/                        # @codegem/cli — точка входа
├── packages/
│   ├── core/                       # @codegem/core — ядро системы
│   ├── context/                    # @codegem/context — детект окружения
│   ├── types/                      # @codegem/types — общие типы
│   ├── fs/                         # @codegem/fs — VirtualTree
│   ├── task-runner/                # @codegem/task-runner — lifecycle задачи
│   ├── template/                   # @codegem/template — generateFiles()
│   ├── json/                       # @codegem/json — updateJson()
│   ├── ast/                        # @codegem/ast — magicast + ts-morph обёртки
│   └── testing/                    # @codegem/testing — утилиты для тестов генераторов
├── generators/
│   ├── generator-generator/        # @codegem/generator-generator — мета-генератор
│   ├── generator-package-json/     # @codegem/generator-package-json
│   ├── generator-license/          # @codegem/generator-license
│   ├── generator-typescript/       # @codegem/generator-typescript
│   ├── generator-eslint/           # @codegem/generator-eslint
│   ├── generator-monorepo/         # @codegem/generator-monorepo
│   └── generator-workspace-package/ # @codegem/generator-workspace-package
├── adapters/
│   ├── adapter-simple/             # @codegem/adapter-simple — встроенный, zero-deps
│   ├── adapter-handlebars/         # @codegem/adapter-handlebars
│   ├── adapter-ejs/                # @codegem/adapter-ejs
│   ├── adapter-eta/                # @codegem/adapter-eta
│   ├── adapter-liquid/             # @codegem/adapter-liquid
│   └── adapter-nunjucks/           # @codegem/adapter-nunjucks
├── presets/
│   ├── preset-eslint-base/         # @codegem/preset-eslint-base
│   ├── preset-eslint-typescript/   # @codegem/preset-eslint-typescript
│   └── preset-eslint-vue/          # @codegem/preset-eslint-vue
├── eslint.config.ts                # единый ESLint-конфиг на весь монорепозиторий
├── lefthook.yml                    # Git-хуки
├── .syncpackrc.js                  # синхронизация зависимостей
├── turbo.json                      # оркестрация задач
├── pnpm-workspace.yaml
├── .changeset/
│   └── config.json
└── package.json
```

## 3. Система типов — @codegem/types

```ts
// packages/types/src/index.ts

// ─── Пакетный менеджер ──────────────────────────────

export type PackageManagerName = 'npm' | 'yarn' | 'pnpm' | 'bun' | 'deno'

export interface PackageManagerInfo {
  name: PackageManagerName
  version: string | null
  detectedVia:
    | 'packageJson.packageManager'
    | 'lockfile'
    | 'workspace-config'
    | 'user-agent'
    | 'user-prompt'
    | 'fallback'

  install: string
  add: (deps: string[], dev?: boolean) => string
  remove: (deps: string[]) => string
  run: (script: string) => string
  exec: (binary: string, args?: string[]) => string
  create: (template: string) => string
  dlx: (pkg: string, args?: string[]) => string

  workspaceConfigFile: string | null
  workspaceProtocol: string
  workspaceFilter: (packageName: string) => string
}

// ─── Автор ──────────────────────────────────────────

export interface AuthorInfo {
  name: string
  email: string | null
  url: string | null
}

// ─── Git ────────────────────────────────────────────

export interface GitRemoteInfo {
  url: string
  hosting: 'github' | 'gitlab' | 'bitbucket' | 'other'
  owner: string
  repo: string
  fullName: string
  httpsUrl: string
  issuesUrl: string | null
  homepageUrl: string
}

export interface GitInfo {
  available: boolean
  insideRepo: boolean
  branch: string | null
  author: AuthorInfo | null
  remote: GitRemoteInfo | null
  rootDir: string | null
}

// ─── Workspace ──────────────────────────────────────

export interface WorkspaceInfo {
  rootDir: string
  packages: string[]
  rootPackageJson: Record<string, unknown>
}

// ─── Контексты ──────────────────────────────────────

export interface MonorepoContext {
  type: 'monorepo'
  rootDir: string
  workspace: WorkspaceInfo
  orgName: string
  workDir: string
  gitInitialized: true
  shouldInitGit: false
  pm: PackageManagerInfo
  git: GitInfo
  author: AuthorInfo
}

export interface StandaloneContext {
  type: 'standalone'
  rootDir: string
  workspace: null
  orgName: null
  workDir: string
  gitInitialized: boolean
  shouldInitGit: boolean
  pm: PackageManagerInfo
  git: GitInfo
  author: AuthorInfo
}

export type GeneratorContext = MonorepoContext | StandaloneContext

// ─── Позиция запуска (где именно мы находимся) ─────

export type RunLocation =
  | 'workspace-root'      // корень монорепозитория
  | 'workspace-package'   // внутри пакета монорепозитория
  | 'standalone'          // отдельный проект
  | 'empty-directory'     // пустой каталог

// ─── Шаблонизатор (адаптер) ─────────────────────────

export interface TemplateAdapter {
  readonly name: string
  readonly extensions: string[]
  setup?(): void | Promise<void>
  render(template: string, data: TemplateData): string | Promise<string>
  registerFilter?(name: string, fn: (...args: unknown[]) => unknown): void
  registerHelper?(name: string, fn: (...args: unknown[]) => unknown): void
}

export type TemplateData = Record<string, unknown>

export type TemplateAdapterFactory = (
  options?: Record<string, unknown>,
) => TemplateAdapter | Promise<TemplateAdapter>

// ─── Lifecycle ──────────────────────────────────────

export type TaskLifecycle =
  | 'before:all'
  | 'after:dir:create'
  | 'after:file:create'
  | 'after:files:write'
  | 'after:all'

export interface TaskContext {
  root: string
  triggerPath: string
  triggerPathAbsolute: string
  options: Record<string, unknown>
}

export interface Task {
  name: string
  lifecycle: TaskLifecycle
  match?: string | RegExp | ((path: string) => boolean)
  cwd?: string | ((ctx: TaskContext) => string)
  command: string | ((ctx: TaskContext) => string)
  args?: string[] | ((ctx: TaskContext) => string[])
  env?: Record<string, string>
  condition?: () => boolean | Promise<boolean>
}

// ─── VirtualTree (интерфейс) ────────────────────────

export interface VirtualTreeInterface {
  read(path: string): string
  write(path: string, content: string): void
  exists(path: string): boolean
  delete(path: string): void
  getChanges(): Map<string, { content: string; action: 'create' | 'update' | 'delete' }>
}

// ─── Генератор ──────────────────────────────────────

/**
 * Основной контракт генератора.
 *
 * TOptions — опции, специфичные для данного генератора.
 * Каждый генератор получает:
 * - tree: VirtualTree для записи файлов
 * - options: пользовательские опции
 * - context: контекст окружения (монорепо/standalone, pm, git, author)
 * - compose: функция для вызова других генераторов на том же tree
 */
export interface Generator<TOptions extends Record<string, unknown> = Record<string, unknown>> {
  /** Уникальное имя генератора */
  name: string

  /** Описание для CLI */
  description: string

  /**
   * В каких позициях генератор доступен.
   * CLI использует это для фильтрации списка.
   */
  availableIn: RunLocation[]

  /**
   * Интерактивный сбор опций (промпты).
   * Вызывается CLI перед generate(), если опции не переданы явно.
   */
  prompt?: (context: GeneratorContext) => Promise<TOptions>

  /**
   * Основная функция генерации.
   */
  generate: (
    tree: VirtualTreeInterface,
    options: TOptions,
    context: GeneratorContext,
    compose: ComposeFn,
  ) => Promise<void>

  /**
   * Задачи, выполняемые после генерации (install, lint, git add...).
   * Могут зависеть от опций и контекста.
   */
  tasks?: Task[] | ((options: TOptions, context: GeneratorContext) => Task[])
}

/**
 * Функция композиции — вызов другого генератора на том же VirtualTree.
 */
export type ComposeFn = <T extends Record<string, unknown>>(
  generator: Generator<T>,
  options: T,
) => Promise<void>

// ─── Манифест плагина ───────────────────────────────

/**
 * Каждый пакет-генератор экспортирует манифест.
 * CLI сканирует установленные пакеты и собирает манифесты.
 */
export interface GeneratorPlugin<TOptions extends Record<string, unknown> = Record<string, unknown>> {
  /** Версия API плагина */
  apiVersion: 1

  /** Генератор */
  generator: Generator<TOptions>

  /**
   * Опциональный адаптер шаблонизатора, используемый генератором.
   * Если не указан — используется @codegem/adapter-simple.
   */
  templateAdapter?: TemplateAdapterFactory
}
```

## 4. Ядро системы — @codegem/core

Реэкспортирует всё необходимое для написания генераторов. Это единственная зависимость, которую должен подключить автор генератора.

```ts
// packages/core/src/index.ts

// Типы
export type {
  Generator,
  GeneratorPlugin,
  ComposeFn,
  GeneratorContext,
  MonorepoContext,
  StandaloneContext,
  RunLocation,
  Task,
  TaskLifecycle,
  TaskContext,
  PackageManagerInfo,
  PackageManagerName,
  AuthorInfo,
  GitInfo,
  GitRemoteInfo,
  WorkspaceInfo,
  TemplateAdapter,
  TemplateAdapterFactory,
  TemplateData,
  VirtualTreeInterface,
} from '@codegem/types'

// Утилиты для генераторов
export { VirtualTree } from '@codegem/fs'
export { generateFiles } from '@codegem/template'
export { updateJson } from '@codegem/json'
export { updateConfig, updateTypeScript, addExport } from '@codegem/ast'
export { TaskRunner } from '@codegem/task-runner'

// Контекст
export {
  detectContext,
  isMonorepo,
  isStandalone,
  resolvePackageName,
  isDirectoryEmpty,
  getRunLocation,
} from '@codegem/context'

// Хелперы
export {
  formatAuthorString,
  formatAuthorObject,
  formatCopyright,
  formatJSDocAuthor,
  formatRepository,
  formatBugs,
  formatPackageJsonMeta,
} from '@codegem/context/format-author'

export {
  detectPackageManager,
  createPackageManagerInfo,
} from '@codegem/context/detect-package-manager'

export {
  detectGitInfo,
  parseRemoteUrl,
  parseAuthorField,
} from '@codegem/context/detect-git'

// Хелпер для определения позиции запуска
export { defineGenerator, definePlugin } from './define'
```

### 4.1. Хелперы defineGenerator и definePlugin

```ts
// packages/core/src/define.ts

import type { Generator, GeneratorPlugin, TemplateAdapterFactory } from '@codegem/types'

/**
 * Типизированный хелпер для создания генератора.
 * Обеспечивает автокомплит и проверку типов.
 */
export function defineGenerator<TOptions extends Record<string, unknown>>(
  config: Generator<TOptions>,
): Generator<TOptions> {
  return config
}

/**
 * Типизированный хелпер для создания плагина.
 */
export function definePlugin<TOptions extends Record<string, unknown>>(
  plugin: GeneratorPlugin<TOptions>,
): GeneratorPlugin<TOptions> {
  return plugin
}
```

> **Примечание:** В `packages/core/src/index.ts` не добавляем реэкспорт из `@codegem/generator-license`, чтобы избежать циклической зависимости. Пользователь импортирует утилиты генераторов напрямую:
> ```ts
> import { formatCopyrightHeader } from '@codegem/generator-license'
> import { isValidLicense, searchLicenses } from '@codegem/generator-license/licenses'
> ```

## 5. Контекст — @codegem/context

### 5.1. Определение позиции запуска

```ts
// packages/context/src/run-location.ts

import type { RunLocation } from '@codegem/types'
import { existsSync, readFileSync, readdirSync } from 'fs'
import { join, resolve, dirname } from 'path'

/**
 * Определяет, где именно мы находимся:
 * - workspace-root: корень монорепозитория (есть pnpm-workspace.yaml / workspaces)
 * - workspace-package: внутри пакета монорепозитория (есть package.json, но выше есть workspace root)
 * - standalone: отдельный проект (есть package.json, нет workspace выше)
 * - empty-directory: пустой каталог
 */
export function getRunLocation(cwd: string): RunLocation {
  const absoluteCwd = resolve(cwd)

  // Пустой каталог?
  if (isDirectoryEmpty(absoluteCwd)) {
    return 'empty-directory'
  }

  // Есть ли workspace root здесь?
  if (isWorkspaceRoot(absoluteCwd)) {
    return 'workspace-root'
  }

  // Есть ли workspace root выше?
  const wsRoot = findWorkspaceRoot(absoluteCwd)
  if (wsRoot && wsRoot !== absoluteCwd) {
    return 'workspace-package'
  }

  // Есть package.json — standalone
  if (existsSync(join(absoluteCwd, 'package.json'))) {
    return 'standalone'
  }

  return 'empty-directory'
}

function isWorkspaceRoot(dir: string): boolean {
  // pnpm
  if (existsSync(join(dir, 'pnpm-workspace.yaml'))) return true

  // npm/yarn/bun — workspaces в package.json
  const pkgPath = join(dir, 'package.json')
  if (existsSync(pkgPath)) {
    try {
      const pkg = JSON.parse(readFileSync(pkgPath, 'utf-8'))
      if (pkg.workspaces) return true
    } catch {}
  }

  return false
}

function findWorkspaceRoot(from: string): string | null {
  let current = resolve(from)
  while (true) {
    if (isWorkspaceRoot(current)) return current
    const parent = dirname(current)
    if (parent === current) return null
    current = parent
  }
}

function isDirectoryEmpty(dir: string): boolean {
  if (!existsSync(dir)) return true
  const entries = readdirSync(dir)
  const meaningful = entries.filter(
    (e) => !e.startsWith('.') || e === '.gitignore',
  )
  return meaningful.length === 0
}
```

### 5.2. Детект контекста, пакетного менеджера, Git, автора

Модули `detect-context.ts`, `detect-package-manager.ts`, `detect-git.ts`, `resolve-author.ts`, `format-author.ts` — вынесены в отдельный пакет `@codegem/context`.

## 6. Адаптеры шаблонизаторов

Каждый адаптер — отдельный пакет, реализующий интерфейс `TemplateAdapter`.

### 6.1. @codegem/adapter-simple — встроенный, zero-deps

```ts
// adapters/adapter-simple/src/index.ts

import type {
  TemplateAdapter,
  TemplateAdapterFactory,
  TemplateData,
} from '@codegem/types'
import { toCamelCase, toPascalCase, toKebabCase, toSnakeCase } from './case'

export class SimpleAdapter implements TemplateAdapter {
  readonly name = 'simple'
  readonly extensions = ['.tmpl', '.template']

  private filters: Map<string, (value: string) => string>

  constructor() {
    this.filters = new Map([
      ['upper', (v) => v.toUpperCase()],
      ['lower', (v) => v.toLowerCase()],
      ['capitalize', (v) => v.charAt(0).toUpperCase() + v.slice(1)],
      ['camel', (v) => toCamelCase(v)],
      ['pascal', (v) => toPascalCase(v)],
      ['kebab', (v) => toKebabCase(v)],
      ['snake', (v) => toSnakeCase(v)],
      ['json', (v) => JSON.stringify(v)],
    ])
  }

  render(template: string, data: TemplateData): string {
    let result = template

    // Условные блоки
    result = result.replace(
      /<%if\s+(\w+(?:\.\w+)*)%>([\s\S]*?)<%endif%>/g,
      (_, key, content) => {
        const value = getNestedValue(data, key)
        return isTruthy(value) ? content : ''
      },
    )

    // Отрицание
    result = result.replace(
      /<%unless\s+(\w+(?:\.\w+)*)%>([\s\S]*?)<%endunless%>/g,
      (_, key, content) => {
        const value = getNestedValue(data, key)
        return isTruthy(value) ? '' : content
      },
    )

    // Итерация
    result = result.replace(
      /<%each\s+(\w+(?:\.\w+)*)%>([\s\S]*?)<%endeach%>/g,
      (_, key, content) => {
        const arr = getNestedValue(data, key)
        if (!Array.isArray(arr)) return ''
        return arr
          .map((item, index) => {
            let itemContent = content
            itemContent = itemContent.replace(/__\$item__/g, String(item))
            itemContent = itemContent.replace(/__\$index__/g, String(index))
            return itemContent
          })
          .join('')
      },
    )

    // Подстановка переменных __name__ и __name|filter__
    result = result.replace(
      /__([a-zA-Z_]\w*(?:\.\w+)*)(?:\|([a-zA-Z_]+)(?::([^_]*))?)?__/g,
      (match, key, filterName, filterArg) => {
        let value = getNestedValue(data, key)

        if ((value === undefined || value === null) && filterName === 'default') {
          return filterArg ?? ''
        }

        if (value === undefined || value === null) return match

        let strValue = String(value)

        if (filterName && this.filters.has(filterName)) {
          strValue = this.filters.get(filterName)!(strValue)
        }

        return strValue
      },
    )

    return result
  }

  registerFilter(name: string, fn: (value: string) => string): void {
    this.filters.set(name, fn)
  }
}

export const createSimpleAdapter: TemplateAdapterFactory = () => new SimpleAdapter()

export default createSimpleAdapter
```

### 6.2. @codegem/adapter-handlebars

```ts
// adapters/adapter-handlebars/src/index.ts

import type {
  TemplateAdapter,
  TemplateAdapterFactory,
  TemplateData,
} from '@codegem/types'

export class HandlebarsAdapter implements TemplateAdapter {
  readonly name = 'handlebars'
  readonly extensions = ['.hbs', '.handlebars']
  private hbs: typeof import('handlebars') | null = null

  async setup(): Promise<void> {
    const handlebars = await import('handlebars')
    this.hbs = handlebars.default ?? handlebars

    // Встроенные хелперы
    this.hbs.registerHelper('eq', (a, b) => a === b)
    this.hbs.registerHelper('ne', (a, b) => a !== b)
    this.hbs.registerHelper('or', (...args) => {
      args.pop()
      return args.some(Boolean)
    })
    this.hbs.registerHelper('and', (...args) => {
      args.pop()
      return args.every(Boolean)
    })

    // Case-хелперы
    this.hbs.registerHelper('camelCase', toCamelCase)
    this.hbs.registerHelper('pascalCase', toPascalCase)
    this.hbs.registerHelper('kebabCase', toKebabCase)
    this.hbs.registerHelper('snakeCase', toSnakeCase)

    this.hbs.registerHelper('json', (v: unknown) =>
      JSON.stringify(v, null, 2),
    )
    this.hbs.registerHelper('year', () => new Date().getFullYear())
  }

  render(template: string, data: TemplateData): string {
    if (!this.hbs) throw new Error('HandlebarsAdapter not initialized')
    const compiled = this.hbs.compile(template, { noEscape: true })
    return compiled(data)
  }

  registerHelper(name: string, fn: (...args: unknown[]) => unknown): void {
    if (!this.hbs) throw new Error('HandlebarsAdapter not initialized')
    this.hbs.registerHelper(name, fn)
  }
}

export const createHandlebarsAdapter: TemplateAdapterFactory = async () => {
  const adapter = new HandlebarsAdapter()
  await adapter.setup()
  return adapter
}

export default createHandlebarsAdapter
```

### 6.3. Аналогично для EJS, Eta, Liquid, Nunjucks

Каждый адаптер:
- Отдельный пакет: `@codegem/adapter-ejs`, `@codegem/adapter-eta`, и т.д.
- Реализует `TemplateAdapter`
- Экспортирует фабрику `TemplateAdapterFactory`
- Подключает соответствующий движок как dependency

## 7. Шаблонизация — @codegem/template

```ts
// packages/template/src/index.ts

import type {
  VirtualTreeInterface,
  TemplateAdapter,
  TemplateData,
} from '@codegem/types'
import { SimpleAdapter } from '@codegem/adapter-simple'
import { readdirSync, readFileSync, statSync } from 'fs'
import { join, relative, extname } from 'path'

const KNOWN_TEMPLATE_EXTENSIONS = new Set([
  '.tmpl', '.template', '.hbs', '.handlebars',
  '.eta', '.ejs', '.liquid', '.njk', '.nunjucks',
])

const BINARY_EXTENSIONS = new Set([
  '.png', '.jpg', '.jpeg', '.gif', '.svg', '.ico', '.webp',
  '.woff', '.woff2', '.ttf', '.eot', '.otf',
  '.zip', '.tar', '.gz', '.pdf',
])

export interface GenerateFilesOptions {
  /**
   * Адаптер шаблонизатора.
   * Если не передан — используется SimpleAdapter (zero-deps).
   */
  adapter?: TemplateAdapter

  /** Расширения файлов, которые НЕ обрабатывать */
  skipExtensions?: string[]

  /** Обрабатывать ли имена файлов/директорий шаблонизатором */
  processFileNames?: boolean
}

/**
 * Генерация файлов из директории шаблонов.
 *
 * Определяет, нужно ли обрабатывать файл, по его расширению:
 * - Расширение совпадает с adapter.extensions → обработать, убрать расширение
 * - Файл без шаблонного расширения → обработать адаптером as-is
 * - Бинарный файл → скопировать без обработки
 */
export async function generateFiles(
  tree: VirtualTreeInterface,
  templateDir: string,
  destination: string,
  data: TemplateData,
  options: GenerateFilesOptions = {},
): Promise<void> {
  const {
    adapter = new SimpleAdapter(),
    skipExtensions = [],
    processFileNames = true,
  } = options

  if (adapter.setup) await adapter.setup()

  const skipSet = new Set([...BINARY_EXTENSIONS, ...skipExtensions])
  const adapterExtensions = new Set(adapter.extensions)
  const files = walkDir(templateDir)

  for (const absolutePath of files) {
    const relativePath = relative(templateDir, absolutePath)
    const content = readFileSync(absolutePath, 'utf-8')
    const ext = extname(relativePath)

    let processedContent: string
    let outputPath: string

    if (skipSet.has(ext)) {
      // Бинарный — as-is
      processedContent = content
      outputPath = relativePath
    } else if (adapterExtensions.has(ext)) {
      // Явное расширение адаптера → обработать, убрать расширение
      processedContent = await adapter.render(content, data)
      outputPath = relativePath.slice(0, -ext.length)
    } else {
      // Обычный файл → обработать адаптером
      processedContent = await adapter.render(content, data)
      outputPath = relativePath
    }

    // Обработка имён файлов
    if (processFileNames) {
      outputPath = await adapter.render(outputPath, data)
    }

    tree.write(join(destination, outputPath), processedContent)
  }
}

function walkDir(dir: string): string[] {
  const results: string[] = []
  for (const entry of readdirSync(dir)) {
    const full = join(dir, entry)
    if (statSync(full).isDirectory()) {
      results.push(...walkDir(full))
    } else {
      results.push(full)
    }
  }
  return results
}
```

## 8. Композиция генераторов

Ключевая идея: функция `compose` передаётся в каждый генератор и позволяет вызывать другие генераторы на том же VirtualTree.

### 8.1. Оркестратор — @codegem/core/runner

```ts
// packages/core/src/runner.ts

import type {
  Generator,
  GeneratorContext,
  ComposeFn,
  Task,
  VirtualTreeInterface,
} from '@codegem/types'
import { VirtualTree } from '@codegem/fs'
import { TaskRunner } from '@codegem/task-runner'
import chalk from 'chalk'

export interface RunGeneratorOptions<TOptions extends Record<string, unknown>> {
  config: Generator<TOptions>
  options: TOptions
  context: GeneratorContext
  dryRun?: boolean
}

export async function runGenerator<TOptions extends Record<string, unknown>>(
  opts: RunGeneratorOptions<TOptions>,
): Promise<{ changes: Map<string, any>; taskLog: string[] }> {
  const { config, options, context, dryRun = false } = opts
  const root = context.type === 'monorepo' ? context.workDir : context.rootDir
  const tree = new VirtualTree(root)
  const taskRunner = new TaskRunner(root)

  // Собираем задачи от всех генераторов (основной + вложенные)
  const allTasks: Task[] = []

  /**
   * Функция композиции.
   * Вызывает другой генератор на том же tree и контексте.
   * Задачи вложенных генераторов собираются в общий пул.
   */
  const compose: ComposeFn = async (childGenerator, childOptions) => {
    // Собираем задачи дочернего генератора
    if (childGenerator.tasks) {
      const childTasks =
        typeof childGenerator.tasks === 'function'
          ? childGenerator.tasks(childOptions, context)
          : childGenerator.tasks
      allTasks.push(...childTasks)
    }

    // Создаём compose для дочернего генератора (рекурсия)
    const childCompose: ComposeFn = async (grandchild, grandchildOptions) => {
      if (grandchild.tasks) {
        const tasks =
          typeof grandchild.tasks === 'function'
            ? grandchild.tasks(grandchildOptions, context)
            : grandchild.tasks
        allTasks.push(...tasks)
      }
      await grandchild.generate(tree, grandchildOptions, context, childCompose)
    }

    await childGenerator.generate(tree, childOptions, context, childCompose)
  }

  // Задачи основного генератора
  if (config.tasks) {
    const mainTasks =
      typeof config.tasks === 'function'
        ? config.tasks(options, context)
        : config.tasks
    allTasks.push(...mainTasks)
  }

  // Лог
  console.log(`\n🔧 Generator: ${chalk.bold(config.name)}`)
  console.log(chalk.dim(`workDir: ${root}`))
  console.log(chalk.dim(`type: ${context.type}`))
  if (context.type === 'monorepo') {
    console.log(chalk.dim(`org: @${context.orgName}`))
  }
  console.log(
    chalk.dim(
      `pm: ${context.pm.name}${context.pm.version ? `@${context.pm.version}` : ''}`,
    ),
  )
  console.log(
    chalk.dim(
      `author: ${context.author.name}${context.author.email ? ` <${context.author.email}>` : ''}`,
    ),
  )
  console.log()

  // Фаза 1: генерация (наполнение VirtualTree)
  await config.generate(tree, options, context, compose)

  // Регистрация всех задач
  taskRunner.registerAll(allTasks)

  // Показать изменения
  tree.printChanges()

  if (dryRun) {
    console.log(
      chalk.yellow('\n🔸 Dry-run: файлы не записаны, задачи не выполнены\n'),
    )
    await simulateTasks(tree, taskRunner, options as Record<string, unknown>)
    return { changes: tree.getChanges(), taskLog: taskRunner.getLog() }
  }

  // Фаза 2: запись + задачи
  await tree.flush(taskRunner, options as Record<string, unknown>)

  console.log(chalk.green('\n✅ Generator complete!\n'))

  return { changes: tree.getChanges(), taskLog: taskRunner.getLog() }
}

async function simulateTasks(
  tree: VirtualTree,
  taskRunner: TaskRunner,
  options: Record<string, unknown>,
): Promise<void> {
  // Показываем задачи, которые будут выполнены
  taskRunner.printPlan()
}
```

### 8.2. Пример композиции: генератор проекта

```
Вызов: generator-project
│
├── compose(generator-package-json, { name, author, license })
│   └── Записывает package.json с базовыми полями
│
├── compose(generator-license, { type: 'MIT', author })
│   └── Записывает LICENSE
│
├── [если TypeScript]
│   └── compose(generator-typescript, { name })
│       ├── Записывает tsconfig.json
│       └── Дописывает в package.json поля для TS
│           (через tree.read → JSON.parse → modify → tree.write)
│
├── [если ESLint]
│   └── compose(generator-eslint, { typescript: true })
│       ├── Записывает .eslintrc.js / eslint.config.js
│       └── Добавляет devDependencies в package.json
│
└── Записывает README.md, src/index.ts, и т.д.
```

## 9. Примеры генераторов

### 9.1. @codegem/generator-package-json

```ts
// generators/generator-package-json/src/index.ts

import {
  definePlugin,
  defineGenerator,
  isMonorepo,
  resolvePackageName,
  formatPackageJsonMeta,
} from '@codegem/core'

interface PackageJsonOptions extends Record<string, unknown> {
  name: string
  description?: string
  license?: string
}

const generator = defineGenerator<PackageJsonOptions>({
  name: 'package-json',
  description: 'Создание package.json',

  availableIn: ['empty-directory', 'workspace-root', 'workspace-package'],

  async prompt(context) {
    const { text, select } = await import('@clack/prompts')

    const name = (await text({
      message: 'Имя пакета:',
      placeholder: 'my-package',
    })) as string

    const license = (await select({
      message: 'Лицензия:',
      options: [
        { value: 'MIT', label: 'MIT' },
        { value: 'Apache-2.0', label: 'Apache 2.0' },
        { value: 'ISC', label: 'ISC' },
        { value: 'UNLICENSED', label: 'Без лицензии' },
      ],
    })) as string

    return { name, license }
  },

  generate(tree, options, context, _compose) {
    const { name, description, license = 'MIT' } = options
    const { pm, git, author } = context

    const packageName = resolvePackageName(context, name)
    const directory = isMonorepo(context)
      ? context.workDir.replace(context.rootDir + '/', '')
      : undefined

    const meta = formatPackageJsonMeta(author, git.remote, directory)

    const pkg: Record<string, unknown> = {
      name: packageName,
      version: '0.0.0',
      description: description ?? '',
      type: 'module',
      license,
      ...meta,
    }

    // Standalone — добавляем packageManager для Corepack
    if (context.type === 'standalone' && pm.version) {
      pkg.packageManager = `${pm.name}@${pm.version}`
    }

    tree.write('package.json', JSON.stringify(pkg, null, 2) + '\n')
  },
})

export default definePlugin({ apiVersion: 1, generator })
```

### 9.2. @codegem/generator-license (продвинутый)

Полнофункциональный генератор лицензий с поддержкой 400+ SPDX-лицензий, живым поиском, умной подстановкой плейсхолдеров и идемпотентностью.

#### Структура пакета

```
generators/generator-license/
├── src/
│   ├── index.ts          # definePlugin + defineGenerator
│   ├── prompts.ts        # Интерактивные промпты (popular + search + custom)
│   ├── licenses.ts       # Работа с SPDX-данными
│   ├── license-text.ts   # Генерация текста с подстановкой плейсхолдеров
│   └── utils.ts          # Хелперы (detectIndent, etc.)
├── tests/
│   ├── license.test.ts        # Основные тесты генерации
│   ├── licenses-data.test.ts  # Тесты поиска/фильтрации
│   ├── compose.test.ts        # Тесты композиции с другими генераторами
│   └── license-text.test.ts   # Тесты генерации текста лицензий
├── package.json
├── tsconfig.json
└── README.md
```

#### package.json

```json
{
  "name": "@codegem/generator-license",
  "version": "0.0.0",
  "description": "License file generator with 400+ SPDX licenses, search, and smart placeholder replacement",
  "type": "module",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    },
    "./licenses": {
      "types": "./dist/licenses.d.ts",
      "import": "./dist/licenses.js"
    }
  },
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "files": ["dist"],
  "scripts": {
    "build": "tsup src/index.ts src/licenses.ts --format esm --dts",
    "dev": "tsup --watch",
    "test": "vitest",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "@codegem/core": "workspace:*",
    "spdx-license-list": "^6.9.0"
  },
  "devDependencies": {
    "@codegem/testing": "workspace:*",
    "@clack/core": "^0.4.1",
    "@clack/prompts": "^0.9.1",
    "picocolors": "^1.1.1",
    "vitest": "^2.0.0",
    "tsup": "^8.3.5",
    "typescript": "^5.7.0"
  },
  "peerDependencies": {
    "@clack/prompts": ">=0.7.0"
  },
  "peerDependenciesMeta": {
    "@clack/prompts": {
      "optional": true
    }
  }
}
```

#### src/licenses.ts — Работа с данными SPDX

```ts
import licensesFullData from 'spdx-license-list/full'

export interface LicenseEntry {
  spdxId: string
  name: string
  osiApproved: boolean
  licenseText: string
}

// ── Популярные лицензии — показываем первыми ──

const POPULAR_IDS = [
  'MIT',
  'Apache-2.0',
  'GPL-3.0-only',
  'GPL-2.0-only',
  'BSD-2-Clause',
  'BSD-3-Clause',
  'ISC',
  'MPL-2.0',
  'LGPL-3.0-only',
  'LGPL-2.1-only',
  'AGPL-3.0-only',
  'Unlicense',
  'BSL-1.0',
  'CC0-1.0',
  'Artistic-2.0',
  'Zlib',
] as const

const allLicenses: Map<string, LicenseEntry> = new Map()

for (const [id, data] of Object.entries(licensesFullData)) {
  allLicenses.set(id, {
    spdxId: id,
    name: (data as any).name,
    osiApproved: (data as any).osiApproved ?? false,
    licenseText: (data as any).licenseText,
  })
}

export function getPopularLicenses(): LicenseEntry[] {
  return POPULAR_IDS
    .map((id) => allLicenses.get(id))
    .filter((l): l is LicenseEntry => l !== undefined)
}

export function getAllLicenses(): LicenseEntry[] {
  return Array.from(allLicenses.values()).sort((a, b) =>
    a.spdxId.localeCompare(b.spdxId),
  )
}

export function searchLicenses(query: string): LicenseEntry[] {
  const q = query.toLowerCase().trim()
  if (!q) return getAllLicenses()

  return getAllLicenses().filter(
    (l) =>
      l.spdxId.toLowerCase().includes(q) ||
      l.name.toLowerCase().includes(q),
  )
}

export function getLicenseById(spdxId: string): LicenseEntry | undefined {
  return allLicenses.get(spdxId)
}

export function isValidLicense(spdxId: string): boolean {
  return allLicenses.has(spdxId)
}

export function getTotalCount(): number {
  return allLicenses.size
}

/**
 * Группировка лицензий по категориям для расширенного UI.
 */
export type LicenseCategory =
  | 'permissive'
  | 'copyleft-weak'
  | 'copyleft-strong'
  | 'public-domain'
  | 'other'

const CATEGORY_MAP: Record<string, LicenseCategory> = {
  'MIT': 'permissive',
  'Apache-2.0': 'permissive',
  'BSD-2-Clause': 'permissive',
  'BSD-3-Clause': 'permissive',
  'ISC': 'permissive',
  'BSL-1.0': 'permissive',
  'Zlib': 'permissive',
  'Artistic-2.0': 'permissive',
  'MPL-2.0': 'copyleft-weak',
  'LGPL-2.1-only': 'copyleft-weak',
  'LGPL-3.0-only': 'copyleft-weak',
  'GPL-2.0-only': 'copyleft-strong',
  'GPL-3.0-only': 'copyleft-strong',
  'AGPL-3.0-only': 'copyleft-strong',
  'Unlicense': 'public-domain',
  'CC0-1.0': 'public-domain',
}

export function getLicenseCategory(spdxId: string): LicenseCategory {
  return CATEGORY_MAP[spdxId] ?? 'other'
}
```

#### src/license-text.ts — Генерация текста лицензии

```ts
import type { AuthorInfo } from '@codegem/types'
import { getLicenseById } from './licenses.js'

export interface LicenseTextOptions {
  spdxId: string
  author: AuthorInfo
  year?: number
  project?: string
}

/**
 * Генерирует финальный текст лицензии с подставленными данными.
 *
 * Обрабатывает все известные форматы плейсхолдеров в SPDX-текстах.
 */
export function generateLicenseText(options: LicenseTextOptions): string {
  const { spdxId, author, project } = options
  const year = options.year ?? new Date().getFullYear()

  const license = getLicenseById(spdxId)
  if (!license) {
    throw new Error(`Unknown SPDX identifier: "${spdxId}"`)
  }

  let text = license.licenseText

  const authorString = formatAuthorForLicense(author)

  // ── Год ──
  text = text
    .replace(/<year>/gi, String(year))
    .replace(/\[year\]/gi, String(year))
    .replace(/\{year\}/gi, String(year))
    .replace(/yyyy/g, String(year))

  // ── Автор / владелец ──
  text = text
    .replace(/<owner>/gi, authorString)
    .replace(/<copyright holders?>/gi, authorString)
    .replace(/<name of copyright owner>/gi, authorString)
    .replace(/<name of author>/gi, authorString)
    .replace(/\[name of copyright owner\]/gi, authorString)
    .replace(/\[fullname\]/gi, authorString)
    .replace(/\[name\]/gi, author.name)
    .replace(/\[email\]/gi, author.email ?? '')

  // ── Проект ──
  if (project) {
    text = text
      .replace(/<program>/gi, project)
      .replace(/<project>/gi, project)
      .replace(/\[project\]/gi, project)
  }

  // ── Паттерн "Copyright (c) <year> <owner>" ──
  text = text.replace(
    /Copyright\s*\(c\)\s*<year>\s*<owner>/gi,
    `Copyright (c) ${year} ${authorString}`,
  )

  // ── Очистка оставшихся плейсхолдеров-инструкций ──
  text = text.replace(
    /^.*<one line to give the program's name.*$/gm,
    '',
  )

  return text.trim() + '\n'
}

function formatAuthorForLicense(author: AuthorInfo): string {
  let result = author.name
  if (author.email) {
    result += ` <${author.email}>`
  }
  return result
}

/**
 * Форматирует строку копирайта для использования в заголовках файлов.
 */
export function formatCopyrightHeader(
  author: AuthorInfo,
  spdxId: string,
  year?: number,
): string {
  const y = year ?? new Date().getFullYear()
  return `Copyright (c) ${y} ${author.name}. Licensed under ${spdxId}.`
}
```

#### src/prompts.ts — Продвинутые промпты

```ts
import { SelectPrompt } from '@clack/core'
import color from 'picocolors'
import {
  getPopularLicenses,
  getAllLicenses,
  getTotalCount,
  getLicenseById,
  isValidLicense,
  getLicenseCategory,
  type LicenseEntry,
  type LicenseCategory,
} from './licenses.js'
import type { GeneratorContext, AuthorInfo } from '@codegem/types'

// ═══════════════════════════════════════════════════════
// SearchSelect — кастомный промпт с поиском и прокруткой
// ═══════════════════════════════════════════════════════

export interface SearchSelectOption<T> {
  value: T
  label: string
  hint?: string
}

interface SearchSelectConfig<T> {
  message: string
  options: SearchSelectOption<T>[]
  maxVisible?: number
  placeholder?: string
}

/**
 * Кастомный select с живым поиском и прокруткой.
 * Использует @clack/core для полного контроля над отрисовкой.
 */
export function searchSelect<T>(config: SearchSelectConfig<T>): Promise<T> {
  const {
    message,
    options: allOptions,
    maxVisible = 10,
    placeholder = 'Введите для поиска...',
  } = config

  let search = ''
  let filteredOptions = [...allOptions]
  let cursorIndex = 0
  let scrollOffset = 0

  function filterOptions(): void {
    const q = search.toLowerCase()
    filteredOptions = q
      ? allOptions.filter(
          (o) =>
            o.label.toLowerCase().includes(q) ||
            String(o.value).toLowerCase().includes(q) ||
            (o.hint?.toLowerCase().includes(q) ?? false),
        )
      : [...allOptions]

    cursorIndex = 0
    scrollOffset = 0
  }

  const prompt = new SelectPrompt({
    options: allOptions.map((o) => ({ value: o.value, label: o.label })),

    render() {
      const state = this.state

      const title = `${color.gray('┌')}  ${color.bold(message)}`

      if (state === 'submit') {
        const selected = filteredOptions[cursorIndex]
        return `${title}\n${color.gray('│')}  ${color.green('✔')} ${selected?.label ?? ''}`
      }

      if (state === 'cancel') {
        return `${title}\n${color.gray('│')}  ${color.red('✖')} Отменено`
      }

      // ── Поле поиска ──
      const searchDisplay = search
        ? `${color.cyan(search)}${color.gray('█')}`
        : color.gray(placeholder)
      const searchLine = `${color.gray('│')}  ${color.yellow('⌕')} ${searchDisplay}`

      // ── Счётчик ──
      const countLine = `${color.gray('│')}  ${color.gray(
        `${filteredOptions.length} из ${allOptions.length} лицензий`,
      )}`

      if (filteredOptions.length === 0) {
        const emptyLine = `${color.gray('│')}  ${color.yellow('Ничего не найдено')}`
        return [title, searchLine, countLine, emptyLine, color.gray('└')].join('\n')
      }

      // ── Прокрутка ──
      if (cursorIndex < scrollOffset) {
        scrollOffset = cursorIndex
      }
      if (cursorIndex >= scrollOffset + maxVisible) {
        scrollOffset = cursorIndex - maxVisible + 1
      }

      const visibleSlice = filteredOptions.slice(scrollOffset, scrollOffset + maxVisible)
      const hasScrollUp = scrollOffset > 0
      const hasScrollDown = scrollOffset + maxVisible < filteredOptions.length

      const lines: string[] = [title, searchLine, countLine]

      if (hasScrollUp) {
        lines.push(`${color.gray('│')}  ${color.dim('  ↑ ещё ' + scrollOffset)}`)
      }

      visibleSlice.forEach((opt, i) => {
        const globalIndex = scrollOffset + i
        const isActive = globalIndex === cursorIndex
        const cursor = isActive ? color.green('●') : color.gray('○')
        const label = isActive ? color.underline(opt.label) : opt.label
        const hint = opt.hint ? color.gray(` (${opt.hint})`) : ''
        lines.push(`${color.gray('│')}  ${cursor} ${label}${hint}`)
      })

      if (hasScrollDown) {
        const remaining = filteredOptions.length - scrollOffset - maxVisible
        lines.push(`${color.gray('│')}  ${color.dim('  ↓ ещё ' + remaining)}`)
      }

      lines.push(
        `${color.gray('│')}`,
        `${color.gray('│')}  ${color.dim('↑↓ навигация · введите текст для поиска · enter выбрать')}`,
        color.gray('└'),
      )

      return lines.join('\n')
    },

    input(char, key) {
      if (key?.name === 'up') {
        if (cursorIndex > 0) cursorIndex--
        return
      }

      if (key?.name === 'down') {
        if (cursorIndex < filteredOptions.length - 1) cursorIndex++
        return
      }

      if (key?.name === 'return') {
        if (filteredOptions.length > 0) {
          this.value = filteredOptions[cursorIndex]?.value
        }
        return
      }

      if (key?.name === 'backspace') {
        search = search.slice(0, -1)
        filterOptions()
        return
      }

      if (char && !key?.ctrl && char.length === 1 && char.charCodeAt(0) >= 32) {
        search += char
        filterOptions()
        return
      }
    },
  })

  return prompt.prompt() as Promise<T>
}

// ═══════════════════════════════════════════════════════
// Промпты генератора лицензий
// ═══════════════════════════════════════════════════════

const SHOW_ALL = Symbol('show_all')
const CUSTOM_INPUT = Symbol('custom_input')

type SelectResult = string | typeof SHOW_ALL | typeof CUSTOM_INPUT

/**
 * Первый экран: популярные лицензии + мета-пункты.
 */
async function promptPopularLicenses(): Promise<SelectResult> {
  const { select, isCancel, cancel } = await import('@clack/prompts')

  const popular = getPopularLicenses()
  const totalCount = getTotalCount()

  const options = [
    ...popular.map((l) => ({
      value: l.spdxId as SelectResult,
      label: `${l.spdxId}`,
      hint: l.name + (l.osiApproved ? ' · OSI ✓' : ''),
    })),
    {
      value: SHOW_ALL as SelectResult,
      label: color.cyan('↳ Показать все лицензии'),
      hint: `${totalCount} вариантов с поиском`,
    },
    {
      value: CUSTOM_INPUT as SelectResult,
      label: color.cyan('↳ Ввести SPDX ID вручную'),
      hint: 'если знаете идентификатор',
    },
  ]

  const result = await select({
    message: 'Выберите лицензию:',
    options,
  })

  if (isCancel(result)) {
    cancel('Отменено.')
    process.exit(0)
  }

  return result as SelectResult
}

/**
 * Полный список с поиском и прокруткой.
 */
async function promptAllLicenses(): Promise<string> {
  const all = getAllLicenses()

  const options = all.map((l) => ({
    value: l.spdxId,
    label: l.spdxId,
    hint: l.name + (l.osiApproved ? ' · OSI ✓' : ''),
  }))

  return searchSelect({
    message: 'Поиск лицензии:',
    options,
    maxVisible: 12,
    placeholder: 'MIT, Apache, GPL...',
  })
}

/**
 * Ручной ввод SPDX ID.
 */
async function promptCustomSpdxId(): Promise<string> {
  const { text, isCancel, cancel } = await import('@clack/prompts')

  const result = await text({
    message: 'Введите SPDX идентификатор:',
    placeholder: 'MIT',
    validate(value) {
      if (!value.trim()) return 'Идентификатор обязателен'
      if (!isValidLicense(value.trim())) {
        return `"${value}" — неизвестный SPDX ID. Проверьте: https://spdx.org/licenses/`
      }
    },
  })

  if (isCancel(result)) {
    cancel('Отменено.')
    process.exit(0)
  }

  return (result as string).trim()
}

/**
 * Полный флоу выбора лицензии.
 * Используется в prompt() генератора.
 */
export async function promptLicenseSelection(): Promise<string> {
  const choice = await promptPopularLicenses()

  if (choice === SHOW_ALL) {
    return promptAllLicenses()
  }

  if (choice === CUSTOM_INPUT) {
    return promptCustomSpdxId()
  }

  return choice as string
}

/**
 * Промпт подтверждения перезаписи существующей лицензии.
 */
export async function promptOverwrite(
  currentLicense: string | null,
): Promise<boolean> {
  const { confirm, isCancel, cancel } = await import('@clack/prompts')

  const message = currentLicense
    ? `Файл LICENSE уже существует (${currentLicense}). Перезаписать?`
    : 'Файл LICENSE уже существует. Перезаписать?'

  const result = await confirm({ message })

  if (isCancel(result)) {
    cancel('Отменено.')
    process.exit(0)
  }

  return result as boolean
}

/**
 * Промпт года для лицензии.
 */
export async function promptYear(): Promise<number> {
  const { text, isCancel, cancel } = await import('@clack/prompts')

  const currentYear = new Date().getFullYear()

  const result = await text({
    message: 'Год копирайта:',
    placeholder: String(currentYear),
    defaultValue: String(currentYear),
    validate(value) {
      const n = Number(value)
      if (isNaN(n) || n < 1970 || n > 2100) {
        return 'Введите корректный год (1970–2100)'
      }
    },
  })

  if (isCancel(result)) {
    cancel('Отменено.')
    process.exit(0)
  }

  return Number(result)
}

/**
 * Показывает информацию о выбранной лицензии (категория, OSI).
 */
export function formatLicenseInfo(spdxId: string): string {
  const license = getLicenseById(spdxId)
  if (!license) return ''

  const category = getLicenseCategory(spdxId)
  const categoryLabels: Record<LicenseCategory, string> = {
    permissive: '🟢 Permissive',
    'copyleft-weak': '🟡 Weak Copyleft',
    'copyleft-strong': '🔴 Strong Copyleft',
    'public-domain': '⚪ Public Domain',
    other: '⚫ Other',
  }

  const parts = [
    `${license.name}`,
    categoryLabels[category],
    license.osiApproved ? 'OSI Approved ✓' : '',
  ].filter(Boolean)

  return parts.join(' · ')
}
```

#### src/utils.ts — Хелперы

```ts
/**
 * Определяет отступ в JSON-файле для сохранения форматирования.
 */
export function detectIndent(json: string): number | string {
  const match = json.match(/^(\s+)"/m)
  if (!match) return 2
  const ws = match[1]
  return ws.includes('\t') ? '\t' : ws.length
}

/**
 * Определяет текущую лицензию из package.json.
 */
export function detectCurrentLicense(
  packageJsonContent: string | null,
): string | null {
  if (!packageJsonContent) return null

  try {
    const pkg = JSON.parse(packageJsonContent)
    return typeof pkg.license === 'string' ? pkg.license : null
  } catch {
    return null
  }
}

/**
 * Определяет текущую лицензию из существующего файла LICENSE.
 * Эвристика: ищет известные паттерны в тексте.
 */
export function detectLicenseFromFile(content: string): string | null {
  const lower = content.toLowerCase()

  if (lower.includes('mit license')) return 'MIT'
  if (lower.includes('apache license') && lower.includes('version 2.0')) return 'Apache-2.0'
  if (lower.includes('gnu general public license') && lower.includes('version 3')) return 'GPL-3.0-only'
  if (lower.includes('gnu general public license') && lower.includes('version 2')) return 'GPL-2.0-only'
  if (lower.includes('isc license')) return 'ISC'
  if (lower.includes('bsd 2-clause')) return 'BSD-2-Clause'
  if (lower.includes('bsd 3-clause')) return 'BSD-3-Clause'
  if (lower.includes('mozilla public license') && lower.includes('2.0')) return 'MPL-2.0'
  if (lower.includes('the unlicense')) return 'Unlicense'

  return null
}
```

#### src/index.ts — Главный файл генератора

```ts
import {
  definePlugin,
  defineGenerator,
  updateJson,
} from '@codegem/core'
import type {
  GeneratorContext,
  VirtualTreeInterface,
  ComposeFn,
  RunLocation,
} from '@codegem/types'
import { getLicenseById, isValidLicense } from './licenses.js'
import { generateLicenseText, formatCopyrightHeader } from './license-text.js'
import {
  detectCurrentLicense,
  detectLicenseFromFile,
} from './utils.js'

// ═══════════════════════════════════════════════════════
// Типы опций
// ═══════════════════════════════════════════════════════

export interface LicenseOptions extends Record<string, unknown> {
  /** SPDX-идентификатор лицензии (например, 'MIT', 'Apache-2.0'). */
  type: string

  /**
   * Год копирайта. По умолчанию — текущий год.
   */
  year?: number

  /**
   * Название проекта (для GPL-подобных лицензий).
   */
  project?: string

  /**
   * Обновить ли поле "license" в package.json.
   * По умолчанию: true.
   */
  updatePackageJson?: boolean

  /**
   * Перезаписать существующий LICENSE без подтверждения.
   * Используется при вызове через compose().
   */
  force?: boolean

  /**
   * Путь к файлу лицензии (относительно корня).
   * По умолчанию: 'LICENSE'.
   */
  outputPath?: string
}

// ═══════════════════════════════════════════════════════
// Генератор
// ═══════════════════════════════════════════════════════

const generator = defineGenerator<LicenseOptions>({
  name: 'license',
  description: 'Генерация файла лицензии (400+ SPDX-лицензий с поиском)',

  // Доступен практически везде — лицензия нужна всегда
  availableIn: [
    'empty-directory',
    'standalone',
    'workspace-root',
    'workspace-package',
  ] satisfies RunLocation[],

  /**
   * Интерактивный сбор опций.
   * Вызывается CLI, когда генератор запускается самостоятельно.
   * При вызове через compose() — prompt() НЕ вызывается,
   * опции передаются явно.
   */
  async prompt(context: GeneratorContext): Promise<LicenseOptions> {
    const { log } = await import('@clack/prompts')
    const color = (await import('picocolors')).default
    const {
      promptLicenseSelection,
      promptYear,
      promptOverwrite,
      formatLicenseInfo,
    } = await import('./prompts.js')

    // ── Определяем текущую лицензию (если обновляем) ──
    let currentLicense: string | null = null

    try {
      const { readFileSync, existsSync } = await import('fs')
      const { join } = await import('path')
      const root = context.type === 'monorepo' ? context.workDir : context.rootDir

      const pkgPath = join(root, 'package.json')
      if (existsSync(pkgPath)) {
        const pkgContent = readFileSync(pkgPath, 'utf-8')
        currentLicense = detectCurrentLicense(pkgContent)
      }

      if (!currentLicense) {
        const licensePath = join(root, 'LICENSE')
        if (existsSync(licensePath)) {
          const licenseContent = readFileSync(licensePath, 'utf-8')
          currentLicense = detectLicenseFromFile(licenseContent)
        }
      }
    } catch {
      // Не критично
    }

    if (currentLicense) {
      log.info(
        `Текущая лицензия: ${color.yellow(currentLicense)} (${formatLicenseInfo(currentLicense)})`,
      )
    }

    // ── Выбор лицензии ──
    const type = await promptLicenseSelection()

    // Показываем информацию о выбранной лицензии
    const info = formatLicenseInfo(type)
    if (info) {
      log.info(info)
    }

    // ── Год ──
    const year = await promptYear()

    // ── Подтверждение перезаписи ──
    let force = false
    if (currentLicense && currentLicense !== type) {
      force = await promptOverwrite(currentLicense)
      if (!force) {
        return { type: currentLicense, year, force: false }
      }
    }

    return {
      type,
      year,
      force: true,
      updatePackageJson: true,
    }
  },

  /**
   * Основная функция генерации.
   *
   * Работает с VirtualTree — не трогает файловую систему напрямую.
   * Поддерживает как создание нового LICENSE, так и обновление существующего.
   */
  async generate(
    tree: VirtualTreeInterface,
    options: LicenseOptions,
    context: GeneratorContext,
    _compose: ComposeFn,
  ): Promise<void> {
    const {
      type: spdxId,
      year,
      project,
      updatePackageJson = true,
      force = false,
      outputPath = 'LICENSE',
    } = options

    // ── Валидация ──
    if (!isValidLicense(spdxId)) {
      throw new Error(
        `Unknown SPDX license identifier: "${spdxId}". ` +
        `Check https://spdx.org/licenses/ for valid identifiers.`,
      )
    }

    // ── Проверка существующего файла ──
    if (tree.exists(outputPath) && !force) {
      const existingContent = tree.read(outputPath)
      const existingLicense = detectLicenseFromFile(existingContent)

      if (existingLicense === spdxId) {
        // Та же лицензия — пропускаем (идемпотентность)
        return
      }

      // Другая лицензия и force не установлен — не перезаписываем молча
      return
    }

    // ── Генерация текста лицензии ──
    const licenseText = generateLicenseText({
      spdxId,
      author: context.author,
      year,
      project,
    })

    tree.write(outputPath, licenseText)

    // ── Обновление package.json ──
    if (updatePackageJson && tree.exists('package.json')) {
      updateJson(tree, 'package.json', (pkg: Record<string, any>) => {
        pkg.license = spdxId
        return pkg
      })
    }
  },

  /**
   * Задачи после генерации.
   * Лицензия не требует install, но можно добавить git add.
   */
  tasks: (options, _context) => [
    {
      name: 'Stage license file',
      lifecycle: 'after:files:write' as const,
      match: (path: string) => path === 'LICENSE' || path === options.outputPath,
      command: 'git',
      args: ['add', options.outputPath ?? 'LICENSE'],
      condition: () => {
        try {
          const { execSync } = require('child_process')
          execSync('git rev-parse --is-inside-work-tree', { stdio: 'ignore' })
          return true
        } catch {
          return false
        }
      },
    },
  ],
})

// ═══════════════════════════════════════════════════════
// Плагин
// ═══════════════════════════════════════════════════════

export default definePlugin({
  apiVersion: 1,
  generator,
})

// ── Реэкспорт для использования в других генераторах ──
export { generator as licenseGenerator }
export type { LicenseOptions }
export {
  getLicenseById,
  isValidLicense,
  searchLicenses,
  getAllLicenses,
  getPopularLicenses,
  getLicenseCategory,
  type LicenseEntry,
  type LicenseCategory,
} from './licenses.js'
export { generateLicenseText, formatCopyrightHeader } from './license-text.js'
```

### 9.3. @codegem/generator-typescript

Дописывает в существующий package.json поля для TypeScript:

```ts
// generators/generator-typescript/src/index.ts

import { definePlugin, defineGenerator, updateJson } from '@codegem/core'

interface TypeScriptOptions extends Record<string, unknown> {
  strict?: boolean
  target?: string
}

const generator = defineGenerator<TypeScriptOptions>({
  name: 'typescript',
  description: 'Добавление TypeScript',

  availableIn: ['empty-directory', 'standalone', 'workspace-package'],

  generate(tree, options, context) {
    const { strict = true, target = 'ES2022' } = options

    // 1. Создаём tsconfig.json
    const tsconfig = {
      compilerOptions: {
        target,
        module: 'ESNext',
        moduleResolution: 'bundler',
        strict,
        esModuleInterop: true,
        skipLibCheck: true,
        forceConsistentCasingInFileNames: true,
        declaration: true,
        declarationMap: true,
        sourceMap: true,
        outDir: './dist',
        rootDir: './src',
      },
      include: ['src'],
      exclude: ['node_modules', 'dist'],
    }

    tree.write('tsconfig.json', JSON.stringify(tsconfig, null, 2) + '\n')

    // 2. Дописываем в package.json поля для TypeScript
    if (tree.exists('package.json')) {
      updateJson(tree, 'package.json', (pkg: Record<string, any>) => {
        pkg.main = './dist/index.js'
        pkg.types = './dist/index.d.ts'

        pkg.exports = {
          '.': {
            types: './dist/index.d.ts',
            import: './dist/index.js',
          },
        }

        pkg.scripts = {
          ...pkg.scripts,
          build: 'tsc',
          dev: 'tsc --watch',
          typecheck: 'tsc --noEmit',
        }

        pkg.devDependencies = {
          ...pkg.devDependencies,
          typescript: '^5.6.0',
        }

        return pkg
      })
    }
  },

  tasks: (_options, context) => [
    {
      name: 'Установка TypeScript',
      lifecycle: 'after:all' as const,
      cwd: '.',
      command: context.pm.add(['typescript'], true),
      condition: () => true,
    },
  ],
})

export default definePlugin({ apiVersion: 1, generator })
```

### 9.4. Композитный генератор — пользовательский

Пример: пользователь создаёт свой генератор в монорепозитории, который комбинирует базовые:

```ts
// tools/generators/my-library/src/index.ts

import { definePlugin, defineGenerator, generateFiles } from '@codegem/core'
import type { ComposeFn, GeneratorContext } from '@codegem/core'

// Импорт генераторов для композиции
import packageJsonPlugin from '@codegem/generator-package-json'
import licensePlugin from '@codegem/generator-license'
import typescriptPlugin from '@codegem/generator-typescript'

// Импорт адаптера шаблонизатора
import createHandlebarsAdapter from '@codegem/adapter-handlebars'

interface MyLibraryOptions extends Record<string, unknown> {
  name: string
  language: 'javascript' | 'typescript'
  withStorybook: boolean
}

const generator = defineGenerator<MyLibraryOptions>({
  name: 'my-library',
  description: 'Создание библиотеки',

  availableIn: ['workspace-root', 'empty-directory'],

  async prompt(context) {
    const { text, select, confirm } = await import('@clack/prompts')

    const name = (await text({
      message: 'Имя библиотеки:',
      placeholder: 'my-lib',
    })) as string

    const language = (await select({
      message: 'Язык:',
      options: [
        { value: 'typescript', label: 'TypeScript' },
        { value: 'javascript', label: 'JavaScript' },
      ],
    })) as 'javascript' | 'typescript'

    const withStorybook = (await confirm({
      message: 'Добавить Storybook?',
    })) as boolean

    return { name, language, withStorybook }
  },

  async generate(tree, options, context, compose) {
    const { name, language, withStorybook } = options

    // ─── 1. Базовый package.json ────────────────────────
    await compose(packageJsonPlugin.generator, {
      name,
      description: `${name} library`,
      license: 'MIT',
    })

    // ─── 2. LICENSE ─────────────────────────────────────
    await compose(licensePlugin.generator, {
      type: 'MIT',
      force: true,
    })

    // ─── 3. TypeScript (если выбран) ────────────────────
    if (language === 'typescript') {
      await compose(typescriptPlugin.generator, {
        strict: true,
        target: 'ES2022',
      })
    }

    // ─── 4. Файлы из шаблонов (с Handlebars) ───────────
    const adapter = await createHandlebarsAdapter()

    await generateFiles(
      tree,
      new URL('../templates', import.meta.url).pathname,
      '.',
      {
        name,
        language,
        withStorybook,
        author: context.author,
        year: new Date().getFullYear(),
      },
      { adapter },
    )

    // ─── 5. Storybook ──────────────────────────────────
    if (withStorybook) {
      await generateFiles(
        tree,
        new URL('../templates-storybook', import.meta.url).pathname,
        '.storybook',
        { name },
        { adapter },
      )
    }
  },

  tasks: (options, context) => {
    const tasks = []

    if (options.withStorybook) {
      tasks.push({
        name: 'Установка Storybook',
        lifecycle: 'after:all' as const,
        cwd: '.',
        command: context.pm.add(
          ['@storybook/vue3-vite', 'storybook'],
          true,
        ),
      })
    }

    tasks.push({
      name: 'ESLint fix',
      lifecycle: 'after:files:write' as const,
      cwd: '.',
      command: context.pm.exec('eslint', ['--fix', '.']),
    })

    return tasks
  },
})

export default definePlugin({
  apiVersion: 1,
  generator,
  templateAdapter: createHandlebarsAdapter,
})
```

## 10. CLI — @codegem/cli

### 10.1. Обнаружение плагинов

```ts
// apps/cli/src/discover.ts

import { readFileSync, existsSync } from 'fs'
import { join, resolve } from 'path'
import type { GeneratorPlugin, RunLocation } from '@codegem/types'

/**
 * Соглашения об именовании:
 * - @codegem/generator-* — официальные генераторы
 * - codegem-generator-* — community генераторы
 * - Локальные: tools/generators/*/src/index.ts — в монорепозитории
 */
const SCOPED_PATTERN = /^@codegem\/generator-/
const COMMUNITY_PATTERN = /^codegem-generator-/

interface DiscoveredGenerator {
  packageName: string
  plugin: GeneratorPlugin
  isLocal: boolean
}

/**
 * Обнаруживает все установленные генераторы.
 */
export async function discoverGenerators(
  cwd: string,
  location: RunLocation,
): Promise<DiscoveredGenerator[]> {
  const generators: DiscoveredGenerator[] = []

  // 1. Из node_modules (установленные пакеты)
  const installed = await discoverFromNodeModules(cwd)
  generators.push(...installed)

  // 2. Из локальных tools/generators/ (в монорепозитории)
  const local = await discoverLocalGenerators(cwd)
  generators.push(...local)

  // 3. Фильтруем по текущей позиции
  return generators.filter((g) =>
    g.plugin.generator.availableIn.includes(location),
  )
}

async function discoverFromNodeModules(
  cwd: string,
): Promise<DiscoveredGenerator[]> {
  const results: DiscoveredGenerator[] = []

  // Читаем package.json текущего проекта
  const pkgPath = join(cwd, 'package.json')
  if (!existsSync(pkgPath)) return results

  const pkg = JSON.parse(readFileSync(pkgPath, 'utf-8'))
  const allDeps = {
    ...pkg.dependencies,
    ...pkg.devDependencies,
  }

  for (const depName of Object.keys(allDeps)) {
    if (SCOPED_PATTERN.test(depName) || COMMUNITY_PATTERN.test(depName)) {
      try {
        const mod = await import(depName)
        const plugin = mod.default as GeneratorPlugin

        if (plugin?.apiVersion === 1 && plugin?.generator) {
          results.push({
            packageName: depName,
            plugin,
            isLocal: false,
          })
        }
      } catch {
        // Пакет не загрузился — пропускаем
      }
    }
  }

  return results
}

async function discoverLocalGenerators(
  cwd: string,
): Promise<DiscoveredGenerator[]> {
  const results: DiscoveredGenerator[] = []

  // Ищем tools/generators/*/src/index.ts
  const generatorsDir = join(cwd, 'tools', 'generators')
  if (!existsSync(generatorsDir)) return results

  const { readdirSync, statSync } = await import('fs')

  for (const entry of readdirSync(generatorsDir)) {
    const entryPath = join(generatorsDir, entry)
    if (!statSync(entryPath).isDirectory()) continue

    // Пробуем несколько вариантов точки входа
    const candidates = [
      join(entryPath, 'src', 'index.ts'),
      join(entryPath, 'src', 'index.js'),
      join(entryPath, 'index.ts'),
      join(entryPath, 'index.js'),
    ]

    for (const candidate of candidates) {
      if (existsSync(candidate)) {
        try {
          const mod = await import(candidate)
          const plugin = mod.default as GeneratorPlugin

          if (plugin?.apiVersion === 1 && plugin?.generator) {
            results.push({
              packageName: `local:${entry}`,
              plugin,
              isLocal: true,
            })
          }
        } catch {
          // Не загрузился
        }
        break
      }
    }
  }

  return results
}
```

### 10.2. Главная точка входа CLI

```ts
// apps/cli/src/index.ts

import { intro, outro, select, confirm, cancel, isCancel } from '@clack/prompts'
import chalk from 'chalk'
import { resolve } from 'path'
import { getRunLocation, detectContext } from '@codegem/context'
import { resolvePackageManager } from '@codegem/context/resolve-package-manager'
import { detectGitInfo } from '@codegem/context/detect-git'
import { resolveAuthor } from '@codegem/context/resolve-author'
import { runGenerator } from '@codegem/core/runner'
import { discoverGenerators } from './discover'
import type { GeneratorContext } from '@codegem/types'

async function main() {
  const cwd = resolve(process.argv[2] ?? '.')

  intro(chalk.bold('💎 CodeGem'))

  // ─── 1. Определяем позицию ──────────────────────────
  const location = getRunLocation(cwd)

  // ─── 2. Собираем контекст ───────────────────────────
  const partialContext = detectContext(cwd)
  const git = detectGitInfo(cwd)
  const pm = await resolvePackageManager(cwd)
  const author = await resolveAuthor(cwd, git)

  const context: GeneratorContext = {
    ...partialContext,
    pm,
    git,
    author,
  } as GeneratorContext

  // ─── 3. Обнаруживаем генераторы ─────────────────────
  const generators = await discoverGenerators(cwd, location)

  if (generators.length === 0) {
    console.log(chalk.yellow('Генераторы не найдены.'))
    console.log(
      chalk.dim('Установите генератор: pnpm add -D @codegem/generator-package-json'),
    )
    process.exit(0)
  }

  // ─── 4. Выбор генератора (или из аргумента) ─────────
  const generatorArg = process.argv[3]
  let selected = generators.find(
    (g) => g.plugin.generator.name === generatorArg,
  )

  if (!selected) {
    const choice = await select({
      message: 'Выберите генератор:',
      options: generators.map((g) => ({
        value: g.plugin.generator.name,
        label: `${g.plugin.generator.name}${g.isLocal ? chalk.dim(' (local)') : ''}`,
        hint: g.plugin.generator.description,
      })),
    })

    if (isCancel(choice)) {
      cancel('Отменено.')
      process.exit(0)
    }

    selected = generators.find(
      (g) => g.plugin.generator.name === (choice as string),
    )!
  }

  const { generator } = selected.plugin

  // ─── 5. Промпты генератора ──────────────────────────
  let options: Record<string, unknown> = {}
  if (generator.prompt) {
    options = await generator.prompt(context)
  }

  // ─── 6. Dry-run? ───────────────────────────────────
  const dryRun = (await confirm({
    message: 'Предпросмотр (dry-run)?',
    initialValue: true,
  })) as boolean

  // ─── 7. Запуск ─────────────────────────────────────
  const { taskLog } = await runGenerator({
    config: generator,
    options,
    context,
    dryRun,
  })

  // ─── 8. Применить после dry-run ────────────────────
  if (dryRun) {
    const apply = (await confirm({
      message: 'Применить изменения?',
    })) as boolean

    if (apply) {
      await runGenerator({
        config: generator,
        options,
        context,
        dryRun: false,
      })
    }
  }

  outro(chalk.green('Готово! 💎'))
}

main().catch(console.error)
```

## 11. Контекстная фильтрация генераторов

```
┌─────────────────────────────────────────────────────────────┐
│                  RunLocation → availableIn                  │
├──────────────────────┬──────────────────────────────────────┤
│  empty-directory     │  generator-monorepo            ✅   │
│                      │  generator-package-json        ✅   │
│                      │  generator-generator           ✅   │
│                      │  generator-license             ✅   │
│                      │  generator-typescript          ✅   │
│                      │  generator-workspace-package   ❌   │
├──────────────────────┼──────────────────────────────────────┤
│  workspace-root      │  generator-monorepo            ❌   │
│                      │  generator-workspace-package   ✅   │
│                      │  generator-generator           ✅   │
│                      │  generator-license             ✅   │
│                      │  generator-eslint              ✅   │
├──────────────────────┼──────────────────────────────────────┤
│  workspace-package   │  generator-monorepo            ❌   │
│                      │  generator-workspace-package   ❌   │
│                      │  generator-typescript          ✅   │
│                      │  generator-license             ✅   │
│                      │  generator-eslint              ✅   │
├──────────────────────┼──────────────────────────────────────┤
│  standalone          │  generator-monorepo            ❌   │
│                      │  generator-workspace-package   ❌   │
│                      │  generator-typescript          ✅   │
│                      │  generator-license             ✅   │
└──────────────────────┴──────────────────────────────────────┘
```

## 12. Полный flow

```
$ codegem
┌─ Detect ──────────────────────────────────────────────┐
│                                                        │
│  1. RunLocation → workspace-root / package / standalone│
│  2. PackageManager → pnpm / npm / yarn / bun / deno   │
│  3. Git → branch, remote, author                       │
│  4. Author → git → package.json → .npmrc → промпт     │
│                                                        │
│  GeneratorContext готов                                 │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─ Discover ────────────────────────────────────────────┐
│                                                        │
│  Сканирование:                                         │
│  ├── node_modules/@codegem/generator-*                 │
│  ├── node_modules/codegem-generator-*                  │
│  └── tools/generators/*/src/index.ts                   │
│                                                        │
│  Фильтрация по RunLocation:                            │
│  └── generator.availableIn.includes(currentLocation)   │
│                                                        │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─ Select ──────────────────────────────────────────────┐
│                                                        │
│  ? Выберите генератор:                                 │
│  ● my-library   Создание библиотеки (local)            │
│  ○ package-json Создание package.json                  │
│  ○ typescript   Добавление TypeScript                  │
│  ○ license      Генерация LICENSE                      │
│  ○ generator    Создание нового генератора             │
│                                                        │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─ Prompt ──────────────────────────────────────────────┐
│                                                        │
│  generator.prompt(context) → options                   │
│                                                        │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─ Generate (с композицией) ────────────────────────────┐
│                                                        │
│  my-library.generate(tree, options, context, compose)  │
│                                                        │
│  ├── compose(generator-package-json, {...})             │
│  │   └── tree.write('package.json', ...)               │
│  │                                                     │
│  ├── compose(generator-license, {...})                  │
│  │   └── tree.write('LICENSE', ...)                    │
│  │                                                     │
│  ├── compose(generator-typescript, {...})               │
│  │   ├── tree.write('tsconfig.json', ...)              │
│  │   └── updateJson(tree, 'package.json', ...)         │
│  │       ↑ дописывает types, exports, scripts          │
│  │                                                     │
│  └── generateFiles(tree, templates/, '.', data,        │
│      { adapter: handlebarsAdapter })                   │
│      └── README.md.hbs → README.md                     │
│      └── src/index.ts.hbs → src/index.ts               │
│                                                        │
└────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─ Dry-run / Apply ────────────────────────────────────┐
│                                                        │
│  ✅ CREATE  package.json                               │
│  ✅ CREATE  LICENSE                                    │
│  ✅ CREATE  tsconfig.json                              │
│  ✅ CREATE  README.md                                  │
│  ✅ CREATE  src/index.ts                               │
│                                                        │
│  ? Применить изменения? → flush() + tasks              │
│                                                        │
│  Tasks (lifecycle):                                    │
│  ├── before:all     → git status                       │
│  ├── after:files:write → eslint --fix                  │
│  └── after:all      → pnpm install                     │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## 13. Мета-генератор — @codegem/generator-generator

Генератор, который создаёт новые генераторы:

```ts
// generators/generator-generator/src/index.ts

import {
  definePlugin,
  defineGenerator,
  generateFiles,
  isMonorepo,
  resolvePackageName,
} from '@codegem/core'

interface GeneratorGeneratorOptions extends Record<string, unknown> {
  name: string
  description: string
  templateEngine: 'simple' | 'handlebars' | 'ejs' | 'eta'
  publishable: boolean
}

const generator = defineGenerator<GeneratorGeneratorOptions>({
  name: 'generator',
  description: 'Создание нового генератора',

  // Доступен в корне монорепо и в пустом каталоге
  availableIn: ['workspace-root', 'empty-directory'],

  async prompt(context) {
    const { text, select, confirm } = await import('@clack/prompts')

    const name = (await text({
      message: 'Имя генератора:',
      placeholder: 'my-component',
      validate: (v) => {
        if (!v.trim()) return 'Имя обязательно'
        if (!/^[a-z][a-z0-9-]*$/.test(v.trim())) {
          return 'Только строчные буквы, цифры и дефис'
        }
      },
    })) as string

    const description = (await text({
      message: 'Описание:',
      placeholder: 'Генератор компонентов Vue',
    })) as string

    const templateEngine = (await select({
      message: 'Шаблонизатор:',
      options: [
        { value: 'simple', label: 'Simple', hint: 'Встроенный, zero-deps' },
        { value: 'handlebars', label: 'Handlebars', hint: '{{var}}, {{#if}}' },
        { value: 'ejs', label: 'EJS', hint: '<%= var %>' },
        { value: 'eta', label: 'Eta', hint: '<%= var %>, быстрый' },
      ],
    })) as string

    const publishable = (await confirm({
      message: 'Публикуемый пакет (npm)?',
      initialValue: false,
    })) as boolean

    return {
      name,
      description,
      templateEngine: templateEngine as GeneratorGeneratorOptions['templateEngine'],
      publishable,
    }
  },

  async generate(tree, options, context) {
    const { name, description, templateEngine, publishable } = options
    const { pm, author } = context

    // Определяем директорию
    const generatorDir = isMonorepo(context)
      ? publishable
        ? `generators/generator-${name}`
        : `tools/generators/${name}`
      : '.'

    const packageName = publishable
      ? resolvePackageName(context, `generator-${name}`)
      : `generator-${name}`

    // ─── package.json ───────────────────────────────
    const adapterPackage =
      templateEngine !== 'simple'
        ? `@codegem/adapter-${templateEngine}`
        : null

    const pkg: Record<string, unknown> = {
      name: packageName,
      version: '0.0.0',
      description,
      type: 'module',
      main: './src/index.ts',
      exports: {
        '.': './src/index.ts',
      },
      dependencies: {
        '@codegem/core': 'workspace:*',
        ...(adapterPackage ? { [adapterPackage]: 'workspace:*' } : {}),
      },
      devDependencies: {
        '@codegem/testing': 'workspace:*',
        vitest: '^2.0.0',
      },
    }

    if (!publishable) {
      pkg.private = true
    }

    tree.write(
      `${generatorDir}/package.json`,
      JSON.stringify(pkg, null, 2) + '\n',
    )

    // ─── src/index.ts ───────────────────────────────
    const adapterImport = adapterPackage
      ? `import createAdapter from '${adapterPackage}'`
      : ''

    const adapterUsage = adapterPackage
      ? `
    const adapter = await createAdapter()

    await generateFiles(
      tree,
      new URL('../templates', import.meta.url).pathname,
      '.',
      { name: options.name },
      { adapter },
    )`
      : `    await generateFiles(
      tree,
      new URL('../templates', import.meta.url).pathname,
      '.',
      { name: options.name },
    )`

    tree.write(
      `${generatorDir}/src/index.ts`,
      `import { definePlugin, defineGenerator, generateFiles } from '@codegem/core'

${adapterImport}

interface ${toPascalCase(name)}Options extends Record<string, unknown> {
  name: string
}

const generator = defineGenerator<${toPascalCase(name)}Options>({
  name: '${name}',
  description: '${description}',

  availableIn: ['workspace-root', 'workspace-package', 'empty-directory'],

  async prompt(context) {
    const { text } = await import('@clack/prompts')

    const name = (await text({
      message: 'Имя:',
      placeholder: 'my-item',
    })) as string

    return { name }
  },

  async generate(tree, options, context, compose) {
    // TODO: реализовать генерацию
${adapterUsage}
  },
})

export default definePlugin({
  apiVersion: 1,
  generator,
  ${adapterPackage ? `templateAdapter: createAdapter,` : ''}
})
`,
    )

    // ─── templates/ ─────────────────────────────────
    const ext = {
      simple: '.template',
      handlebars: '.hbs',
      ejs: '.ejs',
      eta: '.eta',
    }[templateEngine]

    const placeholder = {
      simple: '__name__',
      handlebars: '{{name}}',
      ejs: '<%= name %>',
      eta: '<%= it.name %>',
    }[templateEngine]

    tree.write(
      `${generatorDir}/templates/README.md${ext}`,
      `# ${placeholder}\n\n> TODO: описание\n`,
    )

    // ─── test ───────────────────────────────────────
    tree.write(
      `${generatorDir}/tests/${name}.test.ts`,
      `import { describe, it, expect } from 'vitest'

import { VirtualTree } from '@codegem/core'
import plugin from '../src/index'

describe('${name} generator', () => {
  it('creates files', async () => {
    const tree = new VirtualTree(process.cwd())

    // TODO: добавить контекст
    // await plugin.generator.generate(tree, { name: 'test' }, context, compose)

    // const changes = tree.getChanges()
    // expect(changes.has('README.md')).toBe(true)
  })
})
`,
    )
  },
})

function toPascalCase(str: string): string {
  return str
    .replace(/[-\s]+(.)?/g, (_, c) => (c ? c.toUpperCase() : ''))
    .replace(/^[a-z]/, (c) => c.toUpperCase())
}

export default definePlugin({ apiVersion: 1, generator })
```

## 14. Утилиты для тестирования — @codegem/testing

```ts
// packages/testing/src/index.ts

import type {
  GeneratorContext,
  MonorepoContext,
  StandaloneContext,
  ComposeFn,
  Generator,
  PackageManagerInfo,
  GitInfo,
  AuthorInfo,
} from '@codegem/types'
import { VirtualTree } from '@codegem/fs'
import { createPackageManagerInfo } from '@codegem/context/detect-package-manager'

/**
 * Создаёт мок-контекст для тестирования генераторов.
 */
export function createTestContext(
  overrides: Partial<GeneratorContext> = {},
): GeneratorContext {
  const defaultAuthor: AuthorInfo = {
    name: 'Test Author',
    email: 'test@example.com',
    url: null,
  }

  const defaultGit: GitInfo = {
    available: true,
    insideRepo: true,
    branch: 'main',
    author: defaultAuthor,
    remote: null,
    rootDir: '/test',
  }

  const defaultPm = createPackageManagerInfo('pnpm', '9.0.0', 'fallback')

  if (overrides.type === 'monorepo') {
    return {
      type: 'monorepo',
      rootDir: '/workspace',
      workspace: {
        rootDir: '/workspace',
        packages: ['packages/*'],
        rootPackageJson: { name: '@test-org/root' },
      },
      orgName: 'test-org',
      workDir: '/workspace/packages/test',
      gitInitialized: true,
      shouldInitGit: false,
      pm: defaultPm,
      git: defaultGit,
      author: defaultAuthor,
      ...overrides,
    } as MonorepoContext
  }

  return {
    type: 'standalone',
    rootDir: '/test',
    workspace: null,
    orgName: null,
    workDir: '/test',
    gitInitialized: false,
    shouldInitGit: true,
    pm: defaultPm,
    git: defaultGit,
    author: defaultAuthor,
    ...overrides,
  } as StandaloneContext
}

/**
 * Создаёт compose-функцию для тестов.
 * Реально вызывает дочерние генераторы на том же tree.
 */
export function createTestCompose(
  tree: VirtualTree,
  context: GeneratorContext,
): ComposeFn {
  const compose: ComposeFn = async (childGenerator, childOptions) => {
    await childGenerator.generate(tree, childOptions, context, compose)
  }
  return compose
}

/**
 * Хелпер для быстрого тестирования генератора.
 */
export async function runTestGenerator<T extends Record<string, unknown>>(
  generator: Generator<T>,
  options: T,
  contextOverrides?: Partial<GeneratorContext>,
): Promise<{ tree: VirtualTree; changes: Map<string, any> }> {
  const context = createTestContext(contextOverrides)
  const tree = new VirtualTree(context.workDir)
  const compose = createTestCompose(tree, context)

  await generator.generate(tree, options, context, compose)

  return { tree, changes: tree.getChanges() }
}
```

## 15. Тесты

### 15.1. Тесты генератора лицензий

#### tests/license.test.ts

```ts
import { describe, it, expect } from 'vitest'
import {
  runTestGenerator,
  createTestContext,
  createTestCompose,
} from '@codegem/testing'
import { VirtualTree } from '@codegem/core'
import plugin from '../src/index.js'

describe('generator-license', () => {
  // ─── Базовая генерация ──────────────────────────

  it('creates MIT license file', async () => {
    const { changes } = await runTestGenerator(
      plugin.generator,
      { type: 'MIT', year: 2025, force: true },
    )

    expect(changes.has('LICENSE')).toBe(true)

    const content = changes.get('LICENSE')!.content
    expect(content).toContain('MIT License')
    expect(content).toContain('2025')
    expect(content).toContain('Test Author')
  })

  it('creates Apache-2.0 license file', async () => {
    const { changes } = await runTestGenerator(
      plugin.generator,
      { type: 'Apache-2.0', year: 2025, force: true },
    )

    const content = changes.get('LICENSE')!.content
    expect(content).toContain('Apache License')
    expect(content).toContain('Version 2.0')
  })

  it('creates GPL-3.0-only license file', async () => {
    const { changes } = await runTestGenerator(
      plugin.generator,
      { type: 'GPL-3.0-only', year: 2025, force: true },
    )

    const content = changes.get('LICENSE')!.content
    expect(content).toContain('GNU GENERAL PUBLIC LICENSE')
  })

  // ─── Обновление package.json ────────────────────

  it('updates license field in package.json', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    // Создаём существующий package.json
    tree.write(
      'package.json',
      JSON.stringify(
        { name: 'my-pkg', version: '1.0.0', license: 'ISC' },
        null,
        2,
      ) + '\n',
    )

    await plugin.generator.generate(
      tree,
      { type: 'MIT', year: 2025, force: true, updatePackageJson: true },
      context,
      compose,
    )

    const pkg = JSON.parse(tree.getChanges().get('package.json')!.content)
    expect(pkg.license).toBe('MIT')
    expect(pkg.name).toBe('my-pkg') // остальные поля сохранены
  })

  it('does not update package.json when updatePackageJson is false', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    tree.write(
      'package.json',
      JSON.stringify({ name: 'my-pkg', license: 'ISC' }, null, 2) + '\n',
    )

    await plugin.generator.generate(
      tree,
      { type: 'MIT', force: true, updatePackageJson: false },
      context,
      compose,
    )

    const pkg = JSON.parse(tree.getChanges().get('package.json')!.content)
    expect(pkg.license).toBe('ISC') // не изменился
  })

  // ─── Идемпотентность ────────────────────────────

  it('skips generation if same license already exists', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    // Записываем MIT лицензию
    tree.write('LICENSE', 'MIT License\n\nCopyright (c) 2025 Test Author\n...')

    // Пытаемся сгенерировать ту же — force: false
    await plugin.generator.generate(
      tree,
      { type: 'MIT', force: false },
      context,
      compose,
    )

    const changes = tree.getChanges()
    const licenseChange = changes.get('LICENSE')
    expect(licenseChange?.content).toContain('MIT License')
  })

  it('does not overwrite different license without force', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    tree.write('LICENSE', 'Apache License\nVersion 2.0\n...')

    await plugin.generator.generate(
      tree,
      { type: 'MIT', force: false },
      context,
      compose,
    )

    // Должен остаться Apache
    const content = tree.getChanges().get('LICENSE')!.content
    expect(content).toContain('Apache License')
  })

  // ─── Кастомный путь ─────────────────────────────

  it('supports custom output path', async () => {
    const { changes } = await runTestGenerator(
      plugin.generator,
      { type: 'MIT', force: true, outputPath: 'LICENSE.md' },
    )

    expect(changes.has('LICENSE.md')).toBe(true)
    expect(changes.has('LICENSE')).toBe(false)
  })

  // ─── Валидация ──────────────────────────────────

  it('throws on invalid SPDX ID', async () => {
    await expect(
      runTestGenerator(plugin.generator, {
        type: 'INVALID-LICENSE',
        force: true,
      }),
    ).rejects.toThrow('Unknown SPDX license identifier')
  })

  // ─── Подстановка автора ─────────────────────────

  it('substitutes author name and email in license text', async () => {
    const context = createTestContext({
      type: 'standalone',
      author: {
        name: 'Jane Smith',
        email: 'jane@example.com',
        url: null,
      },
    })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    await plugin.generator.generate(
      tree,
      { type: 'MIT', year: 2025, force: true },
      context,
      compose,
    )

    const content = tree.getChanges().get('LICENSE')!.content
    expect(content).toContain('Jane Smith')
  })
})
```

#### tests/licenses-data.test.ts

```ts
import { describe, it, expect } from 'vitest'
import {
  getAllLicenses,
  getPopularLicenses,
  searchLicenses,
  getLicenseById,
  isValidLicense,
  getLicenseCategory,
  getTotalCount,
} from '../src/licenses.js'

describe('licenses data', () => {
  it('has 400+ licenses', () => {
    expect(getTotalCount()).toBeGreaterThan(400)
  })

  it('returns popular licenses', () => {
    const popular = getPopularLicenses()
    expect(popular.length).toBeGreaterThanOrEqual(15)
    expect(popular[0].spdxId).toBe('MIT')
  })

  it('finds license by ID', () => {
    const mit = getLicenseById('MIT')
    expect(mit).toBeDefined()
    expect(mit!.name).toBe('MIT License')
    expect(mit!.osiApproved).toBe(true)
    expect(mit!.licenseText).toBeTruthy()
  })

  it('validates known license', () => {
    expect(isValidLicense('MIT')).toBe(true)
    expect(isValidLicense('Apache-2.0')).toBe(true)
    expect(isValidLicense('NONEXISTENT')).toBe(false)
  })

  it('searches by SPDX ID', () => {
    const results = searchLicenses('MIT')
    expect(results.some((l) => l.spdxId === 'MIT')).toBe(true)
  })

  it('searches by name', () => {
    const results = searchLicenses('apache')
    expect(results.some((l) => l.spdxId === 'Apache-2.0')).toBe(true)
  })

  it('returns all licenses for empty query', () => {
    const results = searchLicenses('')
    expect(results.length).toBe(getTotalCount())
  })

  it('categorizes licenses correctly', () => {
    expect(getLicenseCategory('MIT')).toBe('permissive')
    expect(getLicenseCategory('GPL-3.0-only')).toBe('copyleft-strong')
    expect(getLicenseCategory('MPL-2.0')).toBe('copyleft-weak')
    expect(getLicenseCategory('Unlicense')).toBe('public-domain')
    expect(getLicenseCategory('SOME-UNKNOWN')).toBe('other')
  })
})
```

#### tests/compose.test.ts

```ts
import { describe, it, expect } from 'vitest'
import { createTestContext, createTestCompose } from '@codegem/testing'
import { VirtualTree } from '@codegem/core'
import packageJsonPlugin from '@codegem/generator-package-json'
import licensePlugin from '../src/index.js'

describe('license generator — composition', () => {
  it('works when composed after package-json generator', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    // 1. Сначала package.json
    await packageJsonPlugin.generator.generate(
      tree,
      { name: 'my-app', license: 'MIT' },
      context,
      compose,
    )

    // 2. Затем лицензия через compose
    await licensePlugin.generator.generate(
      tree,
      { type: 'MIT', year: 2025, force: true, updatePackageJson: true },
      context,
      compose,
    )

    const changes = tree.getChanges()

    // LICENSE создан
    expect(changes.has('LICENSE')).toBe(true)
    expect(changes.get('LICENSE')!.content).toContain('MIT License')

    // package.json обновлён
    const pkg = JSON.parse(changes.get('package.json')!.content)
    expect(pkg.name).toBe('my-app')
    expect(pkg.license).toBe('MIT')
  })

  it('works in monorepo context', async () => {
    const context = createTestContext({
      type: 'monorepo',
      orgName: 'acme',
      author: {
        name: 'ACME Corp',
        email: 'dev@acme.com',
        url: 'https://acme.com',
      },
    })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    await licensePlugin.generator.generate(
      tree,
      { type: 'Apache-2.0', year: 2025, force: true },
      context,
      compose,
    )

    const content = tree.getChanges().get('LICENSE')!.content
    expect(content).toContain('Apache License')
    expect(content).toContain('ACME Corp')
  })

  it('can be called with minimal options from compose', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    // Минимальный вызов — только type и force
    await licensePlugin.generator.generate(
      tree,
      { type: 'ISC', force: true },
      context,
      compose,
    )

    const content = tree.getChanges().get('LICENSE')!.content
    expect(content).toContain('ISC License')
  })
})
```

#### tests/license-text.test.ts

```ts
import { describe, it, expect } from 'vitest'
import {
  generateLicenseText,
  formatCopyrightHeader,
} from '../src/license-text.js'
import type { AuthorInfo } from '@codegem/types'

const testAuthor: AuthorInfo = {
  name: 'John Doe',
  email: 'john@example.com',
  url: null,
}

describe('generateLicenseText', () => {
  it('replaces year and author in MIT', () => {
    const text = generateLicenseText({
      spdxId: 'MIT',
      author: testAuthor,
      year: 2025,
    })

    expect(text).toContain('2025')
    expect(text).toContain('John Doe')
    expect(text).not.toContain('<year>')
    expect(text).not.toContain('<owner>')
  })

  it('replaces placeholders in Apache-2.0', () => {
    const text = generateLicenseText({
      spdxId: 'Apache-2.0',
      author: testAuthor,
      year: 2025,
    })

    expect(text).toContain('Apache License')
    expect(text).toBeTruthy()
  })

  it('uses current year by default', () => {
    const text = generateLicenseText({
      spdxId: 'MIT',
      author: testAuthor,
    })

    expect(text).toContain(String(new Date().getFullYear()))
  })

  it('includes email in author when available', () => {
    const text = generateLicenseText({
      spdxId: 'MIT',
      author: { name: 'Jane', email: 'jane@test.com', url: null },
      year: 2025,
    })

    expect(text).toContain('Jane')
  })

  it('throws on invalid SPDX ID', () => {
    expect(() =>
      generateLicenseText({
        spdxId: 'FAKE-123',
        author: testAuthor,
      }),
    ).toThrow('Unknown SPDX identifier')
  })
})

describe('formatCopyrightHeader', () => {
  it('formats copyright string', () => {
    const header = formatCopyrightHeader(testAuthor, 'MIT', 2025)
    expect(header).toBe('Copyright (c) 2025 John Doe. Licensed under MIT.')
  })

  it('uses current year by default', () => {
    const header = formatCopyrightHeader(testAuthor, 'Apache-2.0')
    expect(header).toContain(String(new Date().getFullYear()))
  })
})
```

### 15.2. Пример теста с композицией (generator-typescript)

```ts
// generators/generator-typescript/tests/typescript.test.ts

import { describe, it, expect } from 'vitest'
import {
  runTestGenerator,
  createTestContext,
  createTestCompose,
} from '@codegem/testing'
import { VirtualTree } from '@codegem/core'
import packageJsonPlugin from '@codegem/generator-package-json'
import typescriptPlugin from '../src/index'

describe('generator-typescript', () => {
  it('creates tsconfig.json', async () => {
    const { changes } = await runTestGenerator(
      typescriptPlugin.generator,
      { strict: true, target: 'ES2022' },
    )

    expect(changes.has('tsconfig.json')).toBe(true)

    const tsconfig = JSON.parse(changes.get('tsconfig.json')!.content)
    expect(tsconfig.compilerOptions.strict).toBe(true)
    expect(tsconfig.compilerOptions.target).toBe('ES2022')
  })

  it('дописывает поля в существующий package.json', async () => {
    const context = createTestContext({ type: 'standalone' })
    const tree = new VirtualTree(context.workDir)
    const compose = createTestCompose(tree, context)

    // Сначала — базовый package.json
    await packageJsonPlugin.generator.generate(
      tree,
      { name: 'my-lib', license: 'MIT' },
      context,
      compose,
    )

    // Затем — TypeScript дописывает
    await typescriptPlugin.generator.generate(
      tree,
      { strict: true },
      context,
      compose,
    )

    const pkg = JSON.parse(tree.getChanges().get('package.json')!.content)

    // Базовые поля сохранились
    expect(pkg.name).toBe('my-lib')
    expect(pkg.license).toBe('MIT')

    // TypeScript-поля добавлены
    expect(pkg.types).toBe('./dist/index.d.ts')
    expect(pkg.devDependencies.typescript).toBeDefined()
    expect(pkg.scripts.typecheck).toBe('tsc --noEmit')
  })
})
```

## 16. Примеры использования генератора лицензий в композиции

Из generator-package-json (или любого проектного генератора):

```ts
// В generate() другого генератора:
async generate(tree, options, context, compose) {
  // ... создание package.json ...

  // Вызов генератора лицензии — prompt() НЕ вызывается,
  // опции передаются явно
  await compose(licensePlugin.generator, {
    type: options.license ?? 'MIT',
    year: new Date().getFullYear(),
    force: true,       // при compose — всегда перезаписываем
    updatePackageJson: true,
  })
}
```

Из пользовательского генератора:

```ts
import licensePlugin from '@codegem/generator-license'

const generator = defineGenerator<MyOptions>({
  // ...
  async generate(tree, options, context, compose) {
    // 1. package.json
    await compose(packageJsonPlugin.generator, { name: options.name })

    // 2. Лицензия — пользователь уже выбрал в промпте
    await compose(licensePlugin.generator, {
      type: options.license,
      force: true,
    })

    // 3. TypeScript
    if (options.typescript) {
      await compose(typescriptPlugin.generator, { strict: true })
    }

    // 4. Свои файлы
    await generateFiles(tree, templatesDir, '.', data)
  },
})
```

Самостоятельный запуск через CLI:

```bash
$ codegem

💎 CodeGem

? Выберите генератор:
  ● license      Генерация файла лицензии (400+ SPDX-лицензий с поиском)
  ○ typescript   Добавление TypeScript
  ○ eslint       Добавление ESLint

# Далее — полный промпт-флоу с поиском лицензий
```

## 17. Инфраструктура монорепозитория

Этот раздел объединяет всю конфигурацию инструментов: Turborepo, pnpm workspace, syncpack, ESLint, Lefthook, Changesets. Все конфиги живут в корне монорепозитория.

### 17.1. pnpm Workspace

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
  - 'generators/*'
  - 'adapters/*'
  - 'presets/*'
```

### 17.2. Turborepo

Turborepo оркестрирует задачи с учётом графа зависимостей между пакетами и кэширует результаты.

```jsonc
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"],
      "inputs": [
        "src/**",
        "tsconfig.json",
        "package.json"
      ]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["build"],
      "inputs": [
        "src/**",
        "tests/**"
      ]
    },
    "lint": {
      "cache": true,
      "inputs": [
        "src/**/*.ts",
        "tests/**/*.ts",
        "../../eslint.config.ts"
      ]
    },
    "typecheck": {
      "dependsOn": ["^build"]
    },
    "sync:check": {
      "cache": false
    }
  }
}
```

Turborepo используется в нескольких контекстах:
- **Локальная разработка**: `pnpm turbo build`, `pnpm turbo test`
- **Git-хуки (Lefthook)**: `pnpm turbo typecheck` в pre-commit, `pnpm turbo run build test lint typecheck` в pre-push
- **CI**: `pnpm turbo run build test lint typecheck`
- **Релиз**: `turbo run build test typecheck` перед `changeset publish`
- **Инкрементальные проверки**: `pnpm turbo run build --filter='...[origin/main]'` — только затронутые пакеты

```
$ pnpm turbo run build test --filter='...[origin/main]'

  Packages in scope: @codegem/fs, @codegem/template, @codegem/core, @codegem/cli
  (только затронутые изменениями + их зависимые)
  • 4 packages need rebuild, 8 cached
  • Build:  4 successful, 8 cached  ← 2 сек вместо 15
  • Test:   4 successful, 8 cached  ← 5 сек вместо 30
```

### 17.3. Syncpack — синхронизация зависимостей

В монорепозитории с десятками пакетов критически важно поддерживать консистентность версий зависимостей. Если `@codegem/generator-license` использует `typescript: "^5.7.0"`, а `@codegem/generator-typescript` — `typescript: "^5.6.0"`, это приводит к непредсказуемому поведению, конфликтам в lock-файле и раздуванию node_modules.

#### Установка

```bash
pnpm add -Dw syncpack
```

#### Конфигурация

```js
// .syncpackrc.js

/** @type {import("syncpack").RcFile} */
const config = {
  // ── Источники package.json ──────────────────────────
  source: [
    'package.json',
    'apps/*/package.json',
    'packages/*/package.json',
    'generators/*/package.json',
    'adapters/*/package.json',
    'presets/*/package.json',
  ],

  // ── Группы версий ──────────────────────────────────
  versionGroups: [
    // 1. Внутренние пакеты воркспейса — всегда workspace:*
    {
      label: 'Внутренние пакеты используют workspace protocol',
      packages: ['**'],
      dependencies: [
        '@codegem/core',
        '@codegem/types',
        '@codegem/fs',
        '@codegem/context',
        '@codegem/template',
        '@codegem/json',
        '@codegem/ast',
        '@codegem/task-runner',
        '@codegem/testing',
        '@codegem/cli',
        '@codegem/adapter-simple',
        '@codegem/adapter-handlebars',
        '@codegem/adapter-ejs',
        '@codegem/adapter-eta',
        '@codegem/adapter-liquid',
        '@codegem/adapter-nunjucks',
        '@codegem/generator-*',
        '@codegem/preset-*',
      ],
      pinVersion: 'workspace:*',
    },

    // 2. TypeScript — единая версия во всём монорепо
    {
      label: 'TypeScript pinned',
      dependencies: ['typescript'],
      pinVersion: '^5.7.0',
    },

    // 3. Vitest — единая версия для всех тестов
    {
      label: 'Vitest pinned',
      dependencies: ['vitest', '@vitest/*'],
      pinVersion: '^2.0.0',
    },

    // 4. Build-инструменты
    {
      label: 'tsup pinned',
      dependencies: ['tsup'],
      pinVersion: '^8.3.5',
    },

    // 5. CLI-зависимости — согласованные версии
    {
      label: 'Clack prompts',
      dependencies: ['@clack/prompts', '@clack/core'],
      policy: 'sameRange',
    },

    // 6. ESLint экосистема
    {
      label: 'ESLint ecosystem',
      dependencies: ['eslint', 'eslint-*', '@eslint/*'],
      policy: 'sameRange',
    },

    // 7. Все остальные — должны совпадать
    {
      label: 'Остальные зависимости должны совпадать',
      packages: ['**'],
      dependencies: ['**'],
      policy: 'sameRange',
    },
  ],

  // ── Группы семантики ───────────────────────────────
  semverGroups: [
    // devDependencies могут использовать ^
    {
      label: 'devDependencies используют ^',
      dependencyTypes: ['dev'],
      packages: ['**'],
      range: '^',
    },
    // dependencies — тоже ^, но строже контролируем через versionGroups
    {
      label: 'dependencies используют ^',
      dependencyTypes: ['prod'],
      packages: ['**'],
      range: '^',
    },
    // peerDependencies — >=
    {
      label: 'peerDependencies используют >=',
      dependencyTypes: ['peer'],
      packages: ['**'],
      range: '>=',
    },
  ],

  // ── Сортировка ─────────────────────────────────────
  sortFirst: [
    'name',
    'version',
    'private',
    'description',
    'type',
    'main',
    'types',
    'exports',
    'files',
    'scripts',
    'dependencies',
    'devDependencies',
    'peerDependencies',
    'peerDependenciesMeta',
    'engines',
    'publishConfig',
    'repository',
    'bugs',
    'homepage',
    'author',
    'license',
    'keywords',
  ],

  // Сортировать ключи внутри dependencies алфавитно
  sortAz: [
    'dependencies',
    'devDependencies',
    'peerDependencies',
    'keywords',
  ],
}

export default config
```

#### Что проверяет syncpack

| Проверка | Описание |
|---|---|
| Workspace protocol | Все `@codegem/*` зависимости используют `workspace:*` |
| Единая версия TypeScript | `typescript` одинаков во всех пакетах |
| Единая версия Vitest | `vitest` одинаков во всех пакетах |
| Единая версия tsup | `tsup` одинаков во всех пакетах |
| Согласованность диапазонов | Одна и та же зависимость не может быть `^5.6.0` в одном пакете и `^5.7.0` в другом |
| Семантика диапазонов | `dependencies` и `devDependencies` используют `^`, `peerDependencies` — `>=` |
| Сортировка полей | Ключи в `package.json` отсортированы по стандарту |
| Сортировка зависимостей | Зависимости внутри секций отсортированы алфавитно |

#### Типичные сценарии использования

**Добавление новой зависимости в пакет:**

```bash
# 1. Добавляем зависимость
cd generators/generator-license
pnpm add spdx-license-list

# 2. Проверяем, что всё синхронизировано
cd ../..
pnpm sync:check

# 3. Если есть конфликты — автоисправление
pnpm sync:fix
```

**Обновление версии зависимости во всём монорепо:**

```bash
# Обновляем typescript во всех пакетах разом
pnpm sync:fix

# Или вручную меняем pinVersion в .syncpackrc.js и запускаем:
pnpm sync:fix:versions
pnpm install
```

**Добавление нового внутреннего пакета:**

```bash
# 1. Создаём пакет
mkdir packages/new-package

# 2. В его package.json используем workspace:* для внутренних зависимостей

# 3. Проверяем
pnpm sync:check
# syncpack автоматически проверит, что @codegem/* используют workspace:*
```

### 17.4. ESLint

#### Философия

Единый ESLint-конфиг в корне монорепозитория. Prettier отключён — `@stylistic` полностью заменяет его. Центральный принцип форматирования — **Clean Diffs**: каждое изменение в git diff затрагивает ровно одну строку.

**Почему один файл, а не по конфигу в каждом пакете:**
- **Консистентность** — невозможно «забыть» правило в одном пакете
- **Прозрачность** — вся логика линтинга видна в одном месте
- **Управление через glob-паттерны** — файл решает, какие правила к чему применяются

#### Структура

Каждый пакет обязан иметь свой `tsconfig.json` — `projectService` автоматически находит ближайший конфиг для type-aware линтинга.

```jsonc
// packages/core/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src",
    "composite": true,
    "declaration": true
  },
  "include": ["src/**/*.ts"],
  "exclude": ["dist", "node_modules", "**/*.test.ts"]
}
```

#### Glob-паттерны как маршрутизация правил

```ts
// eslint.config.ts

// ── Все TypeScript-пакеты (строгие правила) ──────────
const LIBRARY_GLOBS = [
  'packages/core/**/*.ts',
  'packages/fs/**/*.ts',
  'packages/context/**/*.ts',
  'packages/types/**/*.ts',
  'packages/template/**/*.ts',
  'packages/json/**/*.ts',
  'packages/ast/**/*.ts',
  'packages/task-runner/**/*.ts',
  'packages/testing/**/*.ts',
  'generators/**/*.ts',
  'adapters/**/*.ts',
]

// ── CLI-приложение (чуть мягче) ──────────────────────
const APP_GLOBS = [
  'apps/cli/**/*.ts',
]

// ── Тесты (максимально мягкие) ──────────────────────
const TEST_GLOBS = [
  '**/*.test.ts',
  '**/*.spec.ts',
  '**/tests/**/*.ts',
]

// ── Конфиг-файлы ────────────────────────────────────
const CONFIG_GLOBS = [
  '*.config.ts',
  '*.config.js',
  '.syncpackrc.js',
]

// ── Declaration-файлы ───────────────────────────────
const DTS_GLOBS = [
  '**/*.d.ts',
]
```

Добавление нового пакета = добавление одной строки в `LIBRARY_GLOBS`.

#### Слоистая архитектура конфига

```
┌─────────────────────────────────────────────┐
│  Слой 0: Глобальные игнорирования           │  ← node_modules, dist, .turbo
├─────────────────────────────────────────────┤
│  Слой 1: Базовые правила (все .ts)          │  ← @stylistic + code quality
├─────────────────────────────────────────────┤
│  Слой 2: Библиотеки (packages + generators) │  ← type-aware, строгая типизация
├─────────────────────────────────────────────┤
│  Слой 3: CLI-приложение (apps/cli)          │  ← мягче: console разрешён
├─────────────────────────────────────────────┤
│  Слой 4: Тесты                              │  ← ослабленные правила
├─────────────────────────────────────────────┤
│  Слой 5: Конфиг-файлы                       │  ← ещё мягче
├─────────────────────────────────────────────┤
│  Слой 6: Declaration-файлы (.d.ts)          │  ← минимум ограничений
└─────────────────────────────────────────────┘
```

#### Shared-объекты правил

```ts
// ── Clean Diffs: форматирование ─────────────────────

const cleanDiffRules = {
  '@stylistic/comma-dangle': ['error', {
    arrays: 'always-multiline',
    objects: 'always-multiline',
    imports: 'always-multiline',
    exports: 'always-multiline',
    functions: 'always-multiline',
    enums: 'always-multiline',
    generics: 'always-multiline',
    tuples: 'always-multiline',
  }],
  '@stylistic/semi': ['error', 'never'],
  '@stylistic/quotes': ['error', 'single', {
    avoidEscape: true,
    allowTemplateLiterals: false,
  }],
  '@stylistic/indent': ['error', 2, {
    SwitchCase: 1,
    flatTernaryExpressions: false,
    offsetTernaryExpressions: true,
  }],
  '@stylistic/member-delimiter-style': ['error', {
    multiline: { delimiter: 'none' },
    singleline: { delimiter: 'semi', requireLast: false },
  }],
  '@stylistic/brace-style': ['error', '1tbs', { allowSingleLine: true }],
  '@stylistic/arrow-parens': ['error', 'always'],
  '@stylistic/eol-last': ['error', 'always'],
  '@stylistic/no-trailing-spaces': 'error',
  '@stylistic/no-multiple-empty-lines': ['error', { max: 1, maxEOF: 0, maxBOF: 0 }],
  '@stylistic/object-curly-spacing': ['error', 'always'],
  '@stylistic/array-bracket-spacing': ['error', 'never'],
  '@stylistic/comma-spacing': ['error', { before: false, after: true }],
  '@stylistic/key-spacing': ['error', { beforeColon: false, afterColon: true }],
  '@stylistic/keyword-spacing': ['error', { before: true, after: true }],
  '@stylistic/space-before-blocks': ['error', 'always'],
  '@stylistic/space-before-function-paren': ['error', {
    anonymous: 'always',
    named: 'never',
    asyncArrow: 'always',
  }],
  '@stylistic/space-infix-ops': 'error',
  '@stylistic/type-annotation-spacing': 'error',
  '@stylistic/padded-blocks': ['error', 'never'],
} as const

// ── Качество кода ───────────────────────────────────

const codeQualityRules = {
  'no-console': ['warn', { allow: ['warn', 'error'] }],
  'prefer-const': 'error',
  'no-var': 'error',
  'eqeqeq': ['error', 'smart'],
  'no-unused-expressions': 'error',
  'no-duplicate-imports': 'error',
  'no-template-curly-in-string': 'warn',
  'object-shorthand': ['error', 'always'],
  'prefer-template': 'error',
  'prefer-arrow-callback': 'error',
  'no-param-reassign': ['error', { props: false }],
} as const

// ── TypeScript строгие (для библиотек) ──────────────

const strictTypeScriptRules = {
  '@typescript-eslint/explicit-function-return-type': ['error', {
    allowExpressions: true,
    allowTypedFunctionExpressions: true,
    allowHigherOrderFunctions: true,
  }],
  '@typescript-eslint/explicit-module-boundary-types': 'error',
  '@typescript-eslint/no-explicit-any': 'error',
  '@typescript-eslint/strict-boolean-expressions': 'error',
  '@typescript-eslint/no-floating-promises': 'error',
  '@typescript-eslint/no-misused-promises': 'error',
  '@typescript-eslint/await-thenable': 'error',
  '@typescript-eslint/require-await': 'error',
  '@typescript-eslint/consistent-type-imports': ['error', {
    prefer: 'type-imports',
    fixStyle: 'separate-type-imports',
  }],
  '@typescript-eslint/consistent-type-exports': ['error', {
    fixMixedExportsWithInlineTypeSpecifier: true,
  }],
  '@typescript-eslint/no-unused-vars': ['error', {
    argsIgnorePattern: '^_',
    varsIgnorePattern: '^_',
    caughtErrorsIgnorePattern: '^_',
  }],
  '@typescript-eslint/naming-convention': ['error',
    { selector: 'interface', format: ['PascalCase'] },
    { selector: 'typeAlias', format: ['PascalCase'] },
    { selector: 'enum', format: ['PascalCase'] },
    { selector: 'enumMember', format: ['PascalCase', 'UPPER_CASE'] },
  ],
} as const
```

#### Полный конфиг

```ts
// eslint.config.ts

import tseslint from 'typescript-eslint'
import stylistic from '@stylistic/eslint-plugin'

export default tseslint.config(
  // ── Слой 0: Игнорирования ────────────────────────
  {
    ignores: [
      '**/node_modules/',
      '**/dist/',
      '**/.turbo/',
      '**/coverage/',
      '**/*.js',         // только TS в этом проекте
      '!*.config.js',    // кроме конфиг-файлов
      '!.syncpackrc.js',
    ],
  },

  // ── Слой 1: Базовые правила (все .ts файлы) ──────
  {
    files: ['**/*.ts'],
    plugins: {
      '@stylistic': stylistic,
    },
    rules: {
      ...cleanDiffRules,
      ...codeQualityRules,
    },
  },

  // ── Слой 2: Библиотеки (type-aware, строгие) ─────
  {
    files: LIBRARY_GLOBS,
    languageOptions: {
      parser: tseslint.parser,
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: {
      '@typescript-eslint': tseslint.plugin,
    },
    rules: {
      ...strictTypeScriptRules,
    },
  },

  // ── Слой 3: CLI-приложение ────────────────────────
  {
    files: APP_GLOBS,
    languageOptions: {
      parser: tseslint.parser,
      parserOptions: {
        projectService: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
    plugins: {
      '@typescript-eslint': tseslint.plugin,
    },
    rules: {
      // Наследуем type-aware, но мягче
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      '@typescript-eslint/await-thenable': 'error',
      '@typescript-eslint/consistent-type-imports': ['error', {
        prefer: 'type-imports',
        fixStyle: 'separate-type-imports',
      }],
      '@typescript-eslint/no-unused-vars': ['error', {
        argsIgnorePattern: '^_',
        varsIgnorePattern: '^_',
      }],
      // CLI может использовать console
      'no-console': 'off',
      // Return types избыточны в CLI-скриптах
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      // any иногда неизбежен при работе с динамическим импортом плагинов
      '@typescript-eslint/no-explicit-any': 'warn',
    },
  },

  // ── Слой 4: Тесты ────────────────────────────────
  {
    files: TEST_GLOBS,
    rules: {
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/strict-boolean-expressions': 'off',
      '@typescript-eslint/no-floating-promises': 'off',
      '@typescript-eslint/naming-convention': 'off',
      'no-console': 'off',
      'no-unused-expressions': 'off',
    },
  },

  // ── Слой 5: Конфиг-файлы ─────────────────────────
  {
    files: CONFIG_GLOBS,
    rules: {
      '@typescript-eslint/explicit-function-return-type': 'off',
      '@typescript-eslint/explicit-module-boundary-types': 'off',
      '@typescript-eslint/no-explicit-any': 'off',
      'no-console': 'off',
    },
  },

  // ── Слой 6: Declaration-файлы ─────────────────────
  {
    files: DTS_GLOBS,
    rules: {
      '@typescript-eslint/no-explicit-any': 'off',
      '@typescript-eslint/no-unused-vars': 'off',
      '@typescript-eslint/naming-convention': 'off',
    },
  },
)
```

#### Карта применения слоёв

| Файл | Применённые слои |
|---|---|
| `packages/core/src/define.ts` | ignores → базовые (1) → библиотеки (2) |
| `packages/core/src/define.test.ts` | ignores → базовые (1) → библиотеки (2) → тесты (4) |
| `generators/generator-license/src/index.ts` | ignores → базовые (1) → библиотеки (2) |
| `generators/generator-license/tests/license.test.ts` | ignores → базовые (1) → библиотеки (2) → тесты (4) |
| `adapters/adapter-handlebars/src/index.ts` | ignores → базовые (1) → библиотеки (2) |
| `apps/cli/src/index.ts` | ignores → базовые (1) → CLI (3) |
| `apps/cli/src/discover.ts` | ignores → базовые (1) → CLI (3) |
| `eslint.config.ts` | ignores → базовые (1) → конфиги (5) |
| `packages/types/src/index.d.ts` | ignores → базовые (1) → библиотеки (2) → d.ts (6) |

#### Таблица отличий по типу пакета

| Правило | Библиотеки (packages, generators, adapters) | CLI (apps/cli) | Тесты | Конфиги |
|---|---|---|---|---|
| `explicit-function-return-type` | error | off | off | off |
| `explicit-module-boundary-types` | error | off | off | off |
| `no-explicit-any` | error | warn | off | off |
| `strict-boolean-expressions` | error | — | off | — |
| `no-floating-promises` | error | error | off | — |
| `consistent-type-imports` | error | error | наследуется | — |
| `naming-convention` | error | — | off | — |
| `no-console` | warn | off | off | off |

Логика:
- **Библиотеки** — максимальная строгость: это публичный API, каждая функция должна иметь явный return type, `any` пробивает типобезопасность потребителей
- **CLI** — прагматичнее: `console.log` — основной способ вывода, динамический импорт плагинов требует `any`
- **Тесты** — максимально мягкие: магические числа — норма, `any` нужен для моков
- **Конфиги** — не являются продуктовым кодом

#### Type-Aware линтинг через projectService

Для библиотек и CLI включён `projectService: true` — typescript-eslint использует полный анализ типов компилятора:

| Правило | Что ловит |
|---|---|
| `no-floating-promises` | `await` забыт перед async-вызовом |
| `no-misused-promises` | Promise передан туда, где ожидается void |
| `await-thenable` | `await` применён к не-Promise значению |
| `require-await` | `async` функция без `await` внутри |
| `strict-boolean-expressions` | Неявное приведение к boolean |

Требование: каждый пакет обязан иметь свой `tsconfig.json`. `projectService` автоматически находит ближайший — не нужно указывать пути вручную.

#### Интеграция с VS Code

```jsonc
// .vscode/settings.json
{
  // Prettier — выключен
  "prettier.enable": false,
  "editor.formatOnSave": false,

  // ESLint — единственный форматтер
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },

  "[typescript]": {
    "editor.defaultFormatter": "dbaeumer.vscode-eslint"
  }
}
```

### 17.5. Lefthook — Git-хуки

#### Почему Lefthook

| Критерий | Husky + lint-staged | Lefthook |
|---|---|---|
| Конфигурация | Два пакета, `.husky/` + отдельный `lint-staged.config.js` | Один файл `lefthook.yml` |
| Параллельность | Нет из коробки | Встроенная (`parallel: true`) |
| Glob-фильтрация | Через lint-staged | Встроенная (`glob`, `exclude`) |
| Монорепозиторий | Нужны обходные пути для root + packages | Нативная поддержка (`root`) |
| Установка | `postinstall` скрипт | `pnpm lefthook install` — детерминированно |
| Скорость | Node.js runtime | Go-бинарник, мгновенный запуск |

#### Установка

```bash
pnpm add -Dw lefthook
pnpm lefthook install
```

Добавить в корневой `package.json`:

```jsonc
{
  "scripts": {
    "prepare": "lefthook install"
  }
}
```

`prepare` гарантирует, что хуки установятся автоматически после `pnpm install` у каждого разработчика.

#### Конфигурация

```yaml
# lefthook.yml

# ═══════════════════════════════════════════════════════
# pre-commit — быстрые проверки на staged-файлах
# ═══════════════════════════════════════════════════════

pre-commit:
  parallel: true
  commands:

    eslint:
      glob: "*.{ts,js}"
      run: pnpm eslint --no-warn-ignored {staged_files}
      stage_fixed: true    # автоматически добавляет исправленные файлы в индекс

    typecheck:
      glob: "*.ts"
      run: pnpm turbo typecheck
      # typecheck проверяет весь проект (зависимости между пакетами),
      # поэтому не фильтруем по staged_files

    syncpack:
      glob: "**/package.json"
      run: pnpm sync:check

# ═══════════════════════════════════════════════════════
# pre-push — полные проверки перед отправкой
# ═══════════════════════════════════════════════════════

pre-push:
  parallel: true
  commands:

    lint-full:
      run: pnpm turbo lint

    test:
      run: pnpm turbo test

    typecheck:
      run: pnpm turbo typecheck

# ═══════════════════════════════════════════════════════
# commit-msg — валидация формата коммитов
# ═══════════════════════════════════════════════════════

commit-msg:
  commands:
    conventional:
      run: >
        node -e "
          const msg = require('fs').readFileSync(process.argv[1], 'utf-8').trim();
          const pattern = /^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\(.+\))?!?:\s.+/;
          if (!pattern.test(msg)) {
            console.error('❌ Коммит должен соответствовать Conventional Commits:');
            console.error('   feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert(scope): message');
            console.error('   Получено: ' + msg);
            process.exit(1);
          }
        " {1}
```

#### Стратегия: быстрое vs полное

```
git commit
└── pre-commit (быстро, только staged)
    ├── eslint {staged_files}           ~2-5 сек
    ├── typecheck (turbo, кэш)          ~1-3 сек (из кэша)
    └── syncpack                        ~0.5 сек

git push
└── pre-push (полная проверка)
    ├── lint (весь проект)              ~10-15 сек
    ├── test (все тесты)                ~15-30 сек
    └── typecheck                       ~5-10 сек
```

Принцип: **pre-commit** — быстрая обратная связь на staged-файлах, **pre-push** — полная гарантия перед отправкой. Разработчик не ждёт долго при каждом коммите, но не может запушить сломанный код.

#### Ключевые механизмы

**`stage_fixed: true`**

ESLint с `--fix` может изменить файлы. `stage_fixed` автоматически добавляет исправления в индекс — не нужно делать `git add` вручную после автофикса:

```
git commit → eslint --fix → файл изменён → stage_fixed → файл в индексе → коммит
```

**`parallel: true`**

Команды внутри хука выполняются параллельно. ESLint, typecheck и syncpack не зависят друг от друга — нет причины ждать последовательно.

**`{staged_files}` vs полный запуск**

| Хук | Стратегия | Почему |
|---|---|---|
| pre-commit: eslint | `{staged_files}` | Быстро, проверяем только то, что коммитим |
| pre-commit: typecheck | Весь проект | Изменение типа в одном пакете может сломать другой |
| pre-commit: syncpack | Весь проект | Версии проверяются глобально |
| pre-push: * | Весь проект | Финальная гарантия перед push |

**`--no-warn-ignored`**

ESLint 9 выдаёт warning при передаче игнорируемых файлов через CLI. Флаг `--no-warn-ignored` подавляет это — staged-файлы могут включать `.js` из корня, которые попадают в `ignores` конфига.

#### Интеграция с Turborepo

`typecheck` и `test` в хуках запускаются через `pnpm turbo` — это даёт кэширование. Если файлы не менялись, Turbo вернёт результат из кэша мгновенно:

```
$ pnpm turbo typecheck
  • Packages in scope: @codegem/core, @codegem/fs, ...
  • Running typecheck in 12 packages
  • 12 successful, 12 cached  ← 0.3 сек вместо 10
```

#### Пропуск хуков

В исключительных ситуациях (WIP-коммит, merge-конфликт):

```bash
# Пропустить pre-commit
git commit --no-verify -m "wip: experiment"

# Пропустить pre-push
git push --no-verify

# Через переменную окружения
LEFTHOOK=0 git commit -m "wip: skip hooks"
```

#### Локальные переопределения

`lefthook-local.yml` позволяет разработчику локально отключить или переопределить хуки без изменения общего конфига:

```yaml
# lefthook-local.yml (не коммитится)
pre-commit:
  commands:
    typecheck:
      skip: true  # временно отключить typecheck при коммите
```

```gitignore
# .gitignore
lefthook-local.yml  # локальные переопределения разработчика (не коммитим)
```

### 17.6. Changesets — версионирование

#### Начальная версия

Все пакеты монорепозитория стартуют с версии `0.1.0`:

```
SemVer спецификация:

0.x.y — "начальная разработка, всё может измениться"
  Breaking changes допустимы в MINOR (0.MINOR.PATCH)

1.x.y — "публичный API стабилен"
  Breaking changes только в MAJOR

0.1.0, а не 0.0.1, потому что:
- 0.0.x — патчи, семантически "ничего ещё нет"
- 0.1.0 — первый набор функциональности
```

**Чеклист готовности к 1.0.0:**

```
✅ Публичный API определён и задокументирован
✅ API используется в продакшене
✅ Вы готовы соблюдать обратную совместимость
✅ Есть понимание цикла deprecation

Если хотя бы один пункт — нет → оставайтесь на 0.x
```

#### Стратегия версионирования — Grouped (гибрид)

CodeGem использует **Grouped-стратегию** — группы тесно связанных пакетов версионируются вместе, остальные пакеты независимы.

```jsonc
// Группа "core" — единая версия (fixed)
{
  "@codegem/core": "0.3.0",
  "@codegem/cli":  "0.3.0",
  "@codegem/types": "0.3.0"
}

// Группа "infrastructure" — связанные версии (linked)
{
  "@codegem/fs":          "0.2.0",
  "@codegem/template":    "0.2.0",
  "@codegem/json":        "0.2.0",
  "@codegem/ast":         "0.2.0",
  "@codegem/task-runner":  "0.2.0",
  "@codegem/context":     "0.2.0",
  "@codegem/testing":     "0.2.0"
}

// Генераторы — независимые
{
  "@codegem/generator-package-json":       "0.1.0",
  "@codegem/generator-license":            "0.4.0",
  "@codegem/generator-typescript":         "0.2.0",
  "@codegem/generator-eslint":             "0.1.0",
  "@codegem/generator-monorepo":           "0.1.0",
  "@codegem/generator-workspace-package":  "0.1.0",
  "@codegem/generator-generator":          "0.3.0"
}

// Адаптеры — независимые
{
  "@codegem/adapter-simple":      "0.1.0",
  "@codegem/adapter-handlebars":  "0.1.0",
  "@codegem/adapter-ejs":         "0.1.0",
  "@codegem/adapter-eta":         "0.1.0",
  "@codegem/adapter-liquid":      "0.1.0",
  "@codegem/adapter-nunjucks":    "0.1.0"
}
```

**Разница между fixed и linked:**

```
fixed: ["@codegem/core", "@codegem/cli", "@codegem/types"]
─────────────────────────────────────────────────────────
Изменился только @codegem/types (minor)
  → @codegem/types: 0.2.0 → 0.3.0
  → @codegem/core:  0.2.0 → 0.3.0  ← тоже бампится!
  → @codegem/cli:   0.2.0 → 0.3.0  ← тоже бампится!
  Версии ВСЕГДА одинаковые.

linked: ["@codegem/fs", "@codegem/template", "@codegem/json", ...]
─────────────────────────────────────────────────────────
Изменился только @codegem/fs (minor)
  → @codegem/fs:       0.2.0 → 0.3.0
  → @codegem/template: 0.2.0 → 0.2.0  ← НЕ меняется

Изменились оба: @codegem/fs (minor) + @codegem/json (patch)
  → @codegem/fs:   0.2.0 → 0.3.0
  → @codegem/json:  0.1.5 → 0.3.0  ← подтягивается к максимальной
  Версии СИНХРОНИЗИРУЮТСЯ только при одновременном релизе.
```

| Группа | Стратегия | Почему |
|---|---|---|
| core + cli + types | fixed | Изменение типов ломает core и CLI — всегда релизятся вместе |
| infrastructure (fs, template, json...) | linked | Связаны через core, но могут обновляться независимо; при совместном релизе версии синхронизируются |
| Генераторы | independent | Потребляются отдельно, разный темп развития |
| Адаптеры | independent | Обёртки над внешними библиотеками, обновляются по мере необходимости |
| Пресеты | independent | Конфигурации ESLint, не связаны с ядром |

#### Конфигурация Changesets

```jsonc
// .changeset/config.json
{
  "$schema": "https://unpkg.com/@changesets/config@3.0.0/schema.json",
  "changelog": [
    "@changesets/changelog-github",
    { "repo": "codegem/codegem" }
  ],
  "commit": false,
  "fixed": [
    // Ядро — всегда единая версия
    ["@codegem/core", "@codegem/cli", "@codegem/types"]
  ],
  "linked": [
    // Инфраструктура — связанные версии
    [
      "@codegem/fs",
      "@codegem/template",
      "@codegem/json",
      "@codegem/ast",
      "@codegem/task-runner",
      "@codegem/context",
      "@codegem/testing"
    ]
  ],
  // Генераторы, адаптеры, пресеты — полностью независимы
  // (не указаны ни в fixed, ни в linked)
  "access": "public",
  "baseBranch": "main",
  "updateInternalDependencies": "patch",
  "ignore": []
}
```

`updateInternalDependencies: "patch"` — каскадное обновление:

```
Пример каскада:

@codegem/fs: 0.2.0 → 0.3.0 (minor, changeset от разработчика)

  @codegem/template зависит от @codegem/fs
    → package.json: "@codegem/fs": "^0.3.0" (обновлена зависимость)
    → @codegem/template: 0.2.0 → 0.2.1 (автоматический patch бамп)

  @codegem/core зависит от @codegem/template
    → @codegem/core: 0.3.0 → 0.3.1 (автоматический patch бамп)
    → @codegem/cli и @codegem/types: 0.3.0 → 0.3.1 (fixed — бампятся вместе)
```

#### Рабочий процесс

**Ежедневная разработка:**

```bash
# 1. Разработчик создаёт ветку и вносит изменения
git checkout -b feat/license-search

# 2. Вносит изменения в generators/generator-license/...

# 3. Создаёт changeset
pnpm changeset
```

```
Интерактивный промпт changeset:

🦋  Which packages would you like to include?
    ◉ @codegem/generator-license

🦋  Which packages should have a major bump?
    (none — это не breaking change)

🦋  Which packages should have a minor bump?
    ◉ @codegem/generator-license

🦋  Summary:
    Added live search with scrolling for 400+ SPDX licenses
```

```bash
# 4. Changeset создаёт файл:
#    .changeset/happy-dogs-dance.md

# 5. Коммит и PR
git add .
git commit -m "feat(license): add live search for SPDX licenses"
git push
```

Содержимое changeset-файла:

```markdown
---
"@codegem/generator-license": minor
---

Added live search with scrolling for 400+ SPDX licenses
```

**Накопление и релиз:**

```
PR #1: feat(license): add live search       → .changeset/happy-dogs.md
PR #2: fix(fs): fix path resolution          → .changeset/cool-cats.md
PR #3: feat(core): add definePlugin helper   → .changeset/brave-lions.md

Все три мержатся в main
  ↓

CI видит changeset'ы → создаёт "Version Packages" PR:

┌─────────────────────────────────────────────────────┐
│  PR: "Version Packages"                             │
│                                                     │
│  @codegem/generator-license: 0.3.0 → 0.4.0 (minor) │
│  @codegem/fs:                0.2.0 → 0.2.1 (patch)  │
│  @codegem/core:              0.3.0 → 0.4.0 (minor)  │
│  @codegem/cli:               0.3.0 → 0.4.0 (fixed)  │
│  @codegem/types:             0.3.0 → 0.4.0 (fixed)  │
│                                                     │
│  Updates:                                           │
│  - generators/generator-license/package.json        │
│  - generators/generator-license/CHANGELOG.md        │
│  - packages/fs/package.json                         │
│  - packages/fs/CHANGELOG.md                         │
│  - packages/core/package.json                       │
│  - packages/core/CHANGELOG.md                       │
│  - apps/cli/package.json                            │
│  - packages/types/package.json                      │
│  - Удаляет .changeset/happy-dogs.md                 │
│  - Удаляет .changeset/cool-cats.md                  │
│  - Удаляет .changeset/brave-lions.md                │
└─────────────────────────────────────────────────────┘

Мерж "Version Packages" PR → CI публикует в npm
```

#### Сгенерированные CHANGELOG'и

Changesets автоматически генерирует `CHANGELOG.md` в каждом пакете при мерже "Version Packages" PR:

```markdown
# @codegem/generator-license

## 0.4.0

### Minor Changes

- #142 `a1b2c3d` Thanks @developer! - Added live search with scrolling for 400+ SPDX licenses

- #148 `d4e5f6a` Thanks @developer! - Added license categorization (permissive, copyleft, public-domain)

## 0.3.1

### Patch Changes

- #139 `b7c8d9e` Thanks @contributor! - Fixed placeholder replacement in GPL license texts
```

```markdown
# @codegem/core

## 0.4.0

### Minor Changes

- #145 `f0a1b2c` Thanks @developer! - Added definePlugin helper with type inference

### Patch Changes

- Updated dependencies [`a1b2c3d`]:
  - @codegem/fs@0.2.1
  - @codegem/template@0.2.1
```

#### Prerelease (бета-версии)

```bash
# Войти в prerelease mode
pnpm changeset pre enter beta

# Теперь version будет генерировать beta-версии
pnpm changeset version
#   @codegem/core: 0.3.0 → 0.4.0-beta.0

# Ещё изменения + changeset + version
#   @codegem/core: 0.4.0-beta.0 → 0.4.0-beta.1

# Выйти из prerelease mode
pnpm changeset pre exit

# Финальный релиз
pnpm changeset version
#   @codegem/core: 0.4.0-beta.1 → 0.4.0
```

#### Snapshot-релизы (для тестирования PR)

```bash
# Публикация "снимка" без изменения версии
pnpm changeset version --snapshot preview
#   @codegem/core: 0.0.0-preview-20240115-abc1234

pnpm changeset publish --snapshot --tag preview

# Потребитель может установить для тестирования:
npm install @codegem/core@preview
```

#### Карта версионирования пакетов

| Пакет | Группа | Стратегия | Публикуется в npm |
|---|---|---|---|
| `@codegem/core` | core | fixed | ✅ |
| `@codegem/cli` | core | fixed | ✅ |
| `@codegem/types` | core | fixed | ✅ |
| `@codegem/fs` | infrastructure | linked | ✅ |
| `@codegem/template` | infrastructure | linked | ✅ |
| `@codegem/json` | infrastructure | linked | ✅ |
| `@codegem/ast` | infrastructure | linked | ✅ |
| `@codegem/task-runner` | infrastructure | linked | ✅ |
| `@codegem/context` | infrastructure | linked | ✅ |
| `@codegem/testing` | infrastructure | linked | ✅ |
| `@codegem/generator-*` | generators | independent | ✅ |
| `@codegem/adapter-*` | adapters | independent | ✅ |
| `@codegem/preset-*` | presets | independent | ✅ |

### 17.7. CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: 'pnpm'

      - run: pnpm install --frozen-lockfile

      # Проверка синхронизации зависимостей — до билда
      - name: Check dependency versions
        run: pnpm sync:check

      - name: Build
        run: pnpm turbo build

      - name: Typecheck
        run: pnpm turbo typecheck

      - name: Lint
        run: pnpm turbo lint

      - name: Test
        run: pnpm turbo test
```

```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    branches: [main]

concurrency: ${{ github.workflow }}-${{ github.ref }}

jobs:
  release:
    name: Release
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: "pnpm"

      - run: pnpm install --frozen-lockfile

      # Проверка синхронизации зависимостей
      - name: Check dependency versions
        run: pnpm sync:check

      # Turbo кэширует build/test
      - name: Build, Test, Lint, Typecheck
        run: pnpm turbo run build test lint typecheck

      - name: Create Release Pull Request or Publish
        id: changesets
        uses: changesets/action@v1
        with:
          version: pnpm version-packages
          publish: pnpm publish-packages
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

```yaml
# .github/workflows/changeset-check.yml
name: Changeset Check

on:
  pull_request:
    branches: [main]

jobs:
  changeset:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: "pnpm"

      - run: pnpm install

      - name: Check for changesets
        run: |
          # Получаем изменённые пакеты
          CHANGED=$(pnpm turbo run build --dry-run=json \
            --filter='...[origin/main]' | \
            jq -r '.packages[]')

          if [ -z "$CHANGED" ]; then
            echo "No packages changed, skipping"
            exit 0
          fi

          # Проверяем наличие changeset файлов
          CHANGESETS=$(ls .changeset/*.md 2>/dev/null | \
            grep -v README.md | wc -l)

          if [ "$CHANGESETS" -eq 0 ]; then
            echo "::error::No changeset found!"
            echo "Run 'pnpm changeset' to create one"
            echo "Or add 'skip-changeset' label to skip"
            exit 1
          fi
```

### 17.8. Корневой package.json — полная конфигурация

```jsonc
// package.json (root)
{
  "private": true,
  "scripts": {
    // ── Подготовка ──
    "prepare": "lefthook install",

    // ── Билд/тест ──
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "lint:packages": "eslint packages/ generators/ adapters/",
    "lint:apps": "eslint apps/",
    "typecheck": "turbo run typecheck",

    // ── Инкрементальные проверки ──
    "build:changed": "turbo run build --filter='...[origin/main]'",
    "test:changed": "turbo run test --filter='...[origin/main]'",

    // ── Syncpack ──
    "sync:check": "syncpack lint",
    "sync:check:versions": "syncpack list-mismatches",
    "sync:check:format": "syncpack format --check",
    "sync:fix": "syncpack fix-mismatches && syncpack format",
    "sync:fix:versions": "syncpack fix-mismatches",
    "sync:fix:format": "syncpack format",
    "sync:list": "syncpack list",
    "sync:update": "syncpack set-semver-ranges && syncpack fix-mismatches",

    // ── Changesets ──
    "changeset": "changeset",
    "version-packages": "changeset version",
    "publish-packages": "turbo run build test typecheck && changeset publish"
  },
  "devDependencies": {
    // Оркестрация
    "turbo": "^2.0.0",
    "@changesets/cli": "^2.27.0",
    "@changesets/changelog-github": "^0.5.0",
    "syncpack": "^13.0.0",

    // Разработка
    "typescript": "^5.7.0",
    "vitest": "^2.0.0",
    "tsx": "^4.0.0",
    "tsup": "^8.3.5",

    // Линтинг
    "eslint": "^9.0.0",
    "@stylistic/eslint-plugin": "^2.0.0",
    "typescript-eslint": "^8.0.0",

    // AST (для @codegem/ast)
    "magicast": "^0.3.0",
    "ts-morph": "^23.0.0",

    // CLI
    "@clack/prompts": "^0.9.1",
    "@clack/core": "^0.4.1",
    "chalk": "^5.3.0",
    "picocolors": "^1.1.1",
    "minimatch": "^9.0.0",
    "yaml": "^2.4.0",

    // Git-хуки
    "lefthook": "^1.7.0"
  }
}
```

> **Примечание по ESLint:** минимальный набор — три пакета (`eslint`, `@stylistic/eslint-plugin`, `typescript-eslint`). Никаких `eslint-config-prettier`, `eslint-plugin-import`, `@typescript-eslint/parser` отдельно — всё включено в `typescript-eslint` v8. Prettier отключён явно (см. `.vscode/settings.json`).

## 18. Граф зависимостей

```
@codegem/cli
├── @codegem/core
├── @codegem/context
├── @clack/prompts
└── [динамически загружаемые генераторы]

@codegem/core
├── @codegem/types
├── @codegem/fs
├── @codegem/template
├── @codegem/json
├── @codegem/ast
├── @codegem/task-runner
└── @codegem/context

@codegem/template
├── @codegem/types
├── @codegem/fs
└── @codegem/adapter-simple

@codegem/generator-package-json
└── @codegem/core

@codegem/generator-typescript
└── @codegem/core

@codegem/generator-license
├── @codegem/core
└── spdx-license-list              # 400+ лицензий, ~200KB

@codegem/generator-license (devDependencies)
├── @codegem/testing
├── @clack/core                    # для кастомного SearchSelect
├── @clack/prompts                 # для стандартных промптов
├── picocolors                     # цвета в промптах
└── vitest

@codegem/generator-generator
└── @codegem/core

@codegem/adapter-handlebars
├── @codegem/types
└── handlebars

@codegem/adapter-ejs
├── @codegem/types
└── ejs

@codegem/adapter-eta
├── @codegem/types
└── eta

@codegem/testing
├── @codegem/types
├── @codegem/fs
└── @codegem/context
```

## 19. Ключевые архитектурные решения

| Решение | Обоснование |
|---|---|
| Генератор = пакет | Переиспользование, версионирование, публикация |
| `compose` вместо наследования | Плоская композиция, нет diamond problem, каждый генератор самодостаточен |
| Адаптер = пакет | Генератор сам выбирает шаблонизатор, нет глобального реестра |
| `availableIn` на генераторе | CLI автоматически фильтрует — нет мусора в списке |
| `defineGenerator` / `definePlugin` | Типобезопасность + автокомплит без boilerplate |
| `@codegem/core` как единая зависимость | Автор генератора подключает один пакет и получает всё |
| `@codegem/testing` | Тесты генераторов без моков файловой системы |
| Turborepo + Changesets | Быстрые билды, гранулярное версионирование |
| ESM only | Современный стандарт, tree-shaking, top-level await |
| Задачи собираются от всех compose-генераторов | Единый lifecycle, нет дублирования install |
| `spdx-license-list/full` как зависимость | 400+ лицензий с полными текстами, поддерживается сообществом |
| `force` параметр в генераторе лицензий | Различает самостоятельный запуск (промпт подтверждения) и compose (всегда перезаписывает) |
| Идемпотентность (та же лицензия → skip) | Безопасный повторный запуск, не создаёт лишних diff |
| `updatePackageJson` опция | Генератор сам обновляет package.json, не нужен отдельный шаг |
| `outputPath` опция | Поддержка LICENSE.md, COPYING, и т.д. |
| `SearchSelect` через `@clack/core` | Полный контроль над UI, прокрутка 400+ лицензий без зависания |
| `@clack/prompts` как peerDependency (optional) | При использовании через compose промпты не нужны — не тянем лишнее |
| Реэкспорт `licenses.ts` | Другие генераторы могут импортировать `isValidLicense()` для валидации в своих промптах |
| `detectLicenseFromFile` эвристика | Определяет текущую лицензию для информирования пользователя при обновлении |
| Категоризация лицензий | Помогает пользователю понять тип лицензии (permissive/copyleft) при выборе |
| Единый `eslint.config.ts` в корне | Консистентность, один источник правды, управление через glob-паттерны |
| `@stylistic` вместо Prettier | Один инструмент, Clean Diffs, конфигурируемость |
| Lefthook вместо Husky | Один файл, параллельность, Go-бинарник, нативная поддержка монорепо |
| Syncpack | Единый источник правды для версий зависимостей |
| Grouped Changesets (fixed + linked + independent) | Баланс между консистентностью ядра и независимостью генераторов |
| `updateInternalDependencies: "patch"` | Каскадное обновление зависимых пакетов без ручного вмешательства |
