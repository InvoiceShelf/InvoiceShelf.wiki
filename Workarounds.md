## 1. Change the Invoice starting sequence number
If you are migrating from another invoicing software and need your new invoices to start with a specific invoice number, follow these steps to achieve that:
1. Create a dummy invoice through the UI as you usually would - do not remove it until you get to point 5;
2. Open your Database in something like DBerver or MySQL Workbench;
3. Navigate to the invoices table;
4. Change the sequence number for the invoice you just created to be one number below, the one you wish invoices to start with;
5. Return to UI and create your new invoice - it should now have the correct starting number; and lastly
6. Now, you can remove the dummy invoice you created in point 1.

## 2. Access Custom Fields inside the Invoice Blade Template
Here is a code snippet that you could use in the Invoice PDF blades to insert custom fields. This is a workaround and will likely be abstracted away under a helper function in the future.

[[Tutorial Video]](https://www.youtube.com/watch?v=ayAkey4mJm4)

```blade
<!DOCTYPE html>
<html>
@php
    function getCustomFieldValue($model, $slug) {
        // Iterate through the fields collection
        foreach ($model->fields as $field) {
            // Check if the slug matches
            if ($field->customField->slug === $slug) {
                // Return the string_answer
                return $field->string_answer;
            }
        }
        // Return null or a default value if not found
        return null;
    }
@endphp

<head>
  ...
</head>

...

<body>
  ...
  <p>somewhere in your template inside the body tag</p>
  {{ getCustomFieldValue($invoice, 'CUSTOM_FIELD_SLUG') }}
  {{ getCustomFieldValue($invoice->customer, 'CUSTOM_CUSTOMER_FIELD_SLUG') }}
  ...
  </body>
</html>
```