# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Use responsive utility-based grid layouts when arranging UI content across screen sizes.

- `app/components/AttachmentsFormComponent.vue`:

  ```
  class="grid grid-cols-2 2xl:grid-cols-3"
  ```

- `app/components/CaseBrowser.vue`:

  ```
  class="w-full relative grid grid-cols-1 gap-2 lg:grid-cols-[1fr_260px_280px_100px]"
  ```

## Declare component inputs explicitly with Vue prop definitions or prop types.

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

## Declare component events with defineEmits so the component event interface is explicit.

- `app/components/ClearInputButton.vue`:

  ```
  const emit = defineEmits<{
  ```

- `app/components/CreateAccountModal.vue`:

  ```
  const emit = defineEmits<{ close: [boolean] }>();
  ```

## Mark interactive UI elements with cursor-pointer to communicate that they can be activated.

- `app/components/CaseSearchResultCard.vue`:

  ```
  class="cursor-pointer"
  ```

- `app/components/CaseTags.vue`:

  ```
  class="cursor-pointer transition-all hover:bg-sky-200"
  ```
