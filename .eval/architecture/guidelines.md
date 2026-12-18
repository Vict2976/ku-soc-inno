# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Style Vue components with utility classes, using layout and responsive utilities where appropriate.

- `app/components/AttachmentsFormComponent.vue`:

  ```
  class="grid grid-cols-2 2xl:grid-cols-3"
  ```

- `app/components/CaseBrowser.vue`:

  ```
  class="w-full relative grid grid-cols-1 gap-2 lg:grid-cols-[1fr_260px_280px_100px]"
  ```

- `app/components/CaseForm.vue`:

  ```
  class="space-y-4"
  ```

## Declare component props with explicit types so component interfaces are clear.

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

## Use typed event declarations for component emits.

- `app/components/ClearInputButton.vue`:

  ```
  const emit = defineEmits<{
  ```

- `app/components/CreateAccountModal.vue`:

  ```
  const emit = defineEmits<{ close: [boolean] }>();
  ```
