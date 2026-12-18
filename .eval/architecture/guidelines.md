# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Declare component props with explicit types, using Vue prop declarations or PropType where appropriate.

- `app/components/AttachmentsFormComponent.vue`:

  ```
  type: Number,
  ```

- `app/components/CaseDetails.vue`:

  ```
  const props = defineProps({
  ```

- `app/components/CaseSearchResultCard.vue`:

  ```
  type: Object as PropType<CaseSerialized>,
  ```

## Use typed defineEmits declarations for component events.

- `app/components/ClearInputButton.vue`:

  ```
  const emit = defineEmits<{
  ```

- `app/components/CreateAccountModal.vue`:

  ```
  const emit = defineEmits<{ close: [boolean] }>();
  ```

## Apply utility classes in templates for component layout and visual styling.

- `app/components/AttachmentsFormComponent.vue`:

  ```
  class="grid grid-cols-2 2xl:grid-cols-3"
  ```

- `app/components/BarrierItem.vue`:

  ```
  class="bg-indigo-50 py-1 px-2 items-center flex justify-between rounded-lg border border-indigo-300"
  ```

- `app/components/CaseBrowser.vue`:

  ```
  class="w-full relative grid grid-cols-1 gap-2 lg:grid-cols-[1fr_260px_280px_100px]"
  ```

## Give interactive controls clear cursor and hover or active affordances.

- `app/components/BarrierItem.vue`:

  ```
  class="rounded-full bg-transparent border border-indigo-500 text-indigo-500 hover:bg-indigo-200 active:bg-indigo-300 cursor-pointer"
  ```

- `app/components/CaseCategorySelector.vue`:

  ```
  class="p-0 text-gray-400 transition-all hover:text-gray-600 cursor-pointer"
  ```

- `app/components/CaseSearchResultCard.vue`:

  ```
  class="cursor-pointer"
  ```

- `app/components/CaseTags.vue`:

  ```
  class="cursor-pointer transition-all hover:bg-sky-200"
  ```
