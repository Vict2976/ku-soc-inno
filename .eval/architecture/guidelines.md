# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Make Vue component inputs and events explicit with typed props, models, or emits.

- `app/components/CaseCategorySelector.vue`:

  ```
  const value = defineModel<string[]>({ default: () => [] });
  ```

- `app/components/CaseDetails.vue`:

  ```
  const props = defineProps({
  ```

- `app/components/CaseSearchResultCard.vue`:

  ```
  type: Object as PropType<CaseSerialized>,
  ```

- `app/components/ClearInputButton.vue`:

  ```
  const emit = defineEmits<{
  ```

- `app/components/CreateAccountModal.vue`:

  ```
  const emit = defineEmits<{ close: [boolean] }>();
  ```

## Use utility classes to express component layout, spacing, and visual states.

- `app/components/AttachmentsFormComponent.vue`:

  ```
  class="grid grid-cols-2 2xl:grid-cols-3"
  ```

- `app/components/BarrierItem.vue`:

  ```
  class="bg-indigo-50 py-1 px-2 items-center flex justify-between rounded-lg border border-indigo-300"
  ```

- `app/components/BarrierItem.vue`:

  ```
  class="rounded-full bg-transparent border border-indigo-500 text-indigo-500 hover:bg-indigo-200 active:bg-indigo-300 cursor-pointer"
  ```

- `app/components/CaseBrowser.vue`:

  ```
  class="w-full relative grid grid-cols-1 gap-2 lg:grid-cols-[1fr_260px_280px_100px]"
  ```

## Give interactive elements visible interaction affordances such as pointer cursors and hover or transition states.

- `app/components/CaseSearchResultCard.vue`:

  ```
  class="cursor-pointer"
  ```

- `app/components/CaseTags.vue`:

  ```
  class="cursor-pointer transition-all hover:bg-sky-200"
  ```

- `app/components/ClearInputButton.vue`:

  ```
  class="h-full flex items-center text-xl cursor-pointer hover:text-dimmed text-dimmed/80 transition-all"
  ```

## Mark password-entry fields with the password input type.

- `app/components/ChangePasswordForm.vue`:

  ```
  type="password"
  ```

- `app/components/CreateAccountForm.vue`:

  ```
  type="password"
  ```

## Parse numeric environment values explicitly and provide a default for missing or unusable configuration.

- `nuxt.config.ts`:

  ```
  function getNumEnvOrDefault(inp: string | undefined, def: number): number {
  ```

- `nuxt.config.ts`:

  ```
  const inpNum = parseInt(inp);
  ```
