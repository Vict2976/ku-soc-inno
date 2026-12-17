# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Implement API endpoints with Nuxt event handlers, and validate request bodies with Zod before processing them.

- `server/api/auth/change-email.post.ts`:

  ```
  export default defineEventHandler(async (event) => {
  ```

- `server/api/auth/change-password.post.ts`:

  ```
  export default defineEventHandler(async (event) => {
  ```

- `server/api/auth/change-password.post.ts`:

  ```
  const bodySchema = z.object({
  ```

- `server/api/auth/login.post.ts`:

  ```
  const bodySchema = z.object({
  ```

## Validate route parameters with strict Zod object schemas before using them in endpoint logic.

- `server/api/cases/[caseId]/index.delete.ts`:

  ```
  const paramDto = z.strictObject({
  ```

- `server/api/cases/[caseId]/index.get.ts`:

  ```
  const paramDto = z.strictObject({
  ```

- `server/api/cases/[caseId]/index.patch.ts`:

  ```
  const paramDto = z.strictObject({
  ```

- `server/api/cases/[caseId]/solution.post.ts`:

  ```
  const paramDto = z.strictObject({
  ```

## Use named composables for reusable UI behavior and Nuxt composables for route, overlay, and toast interactions.

- `app/composables/useModals.ts`:

  ```
  export function useModals() {
  ```

- `app/composables/useToasters.ts`:

  ```
  export function useToasters() {
  ```

- `app/composables/useModals.ts`:

  ```
  const overlay = useOverlay();
  ```

- `app/composables/useToasters.ts`:

  ```
  const route = useRoute();
  ```

## Define Pinia stores with setup-style store functions and refs for reactive state.

- `app/stores/useSolutionsStore.ts`:

  ```
  export const useSolutionsStore = defineStore("solutions", () => {
  ```

- `app/stores/useVersionStore.ts`:

  ```
  export const useVersionStore = defineStore("versionStore", () => {
  ```

- `app/stores/useSolutionsStore.ts`:

  ```
  const solutions = ref<SolutionSerialized[]>([]);
  ```

- `app/stores/useVersionStore.ts`:

  ```
  const version = ref("");
  ```

## Use strict Zod object schemas for sensitive authentication payloads such as password reset and email verification.

- `server/api/auth/reset-password.post.ts`:

  ```
  const bodyDto = z.strictObject({
  ```

- `server/api/auth/verify-email.post.ts`:

  ```
  const bodyDto = z.strictObject({
  ```

## Use Nuxt route middleware to inspect the user session when enforcing protected-route access.

- `app/middleware/auth.ts`:

  ```
  export default defineNuxtRouteMiddleware((to, _from) => {
  ```

- `app/middleware/auth.ts`:

  ```
  const sess = useUserSession();
  ```
