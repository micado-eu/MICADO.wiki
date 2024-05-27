# Explanation of the Translation Flow in MICADO Platform

The translation flow in the MICADO platform involves several steps, ensuring that content is properly managed, translated, and published.

## Translation Flow Description

1. **Creating Content**
   - Users create content using a form. The parts of the form that will be translated have a button with three options:
     1. **Editing:** Default option for new content indicating that the user is still editing.
     2. **Translatable:** Indicates that the content is ready for translation.
     3. **Translating:** Automatically set when Weblate starts the translation process.
   - After filling in the form, users can choose to publish or save the content.

2. **Saving the Content**
   - When the user clicks the save button:
     - The content is saved in the `entity_translation` table.
     - The base language content is also saved in the `entity_translation_prod` table, regardless of its published status.

3. **Translating the Content**
   - After saving, Weblate takes content in the `translatable` state from the `entity_translation` table.
   - The state changes from `translatable` to `translating`.
   - When translation is complete, actions depend on the published status:
     1. **Published Content:**
        - Translated content is saved in both `entity_translation` and `entity_translation_prod` tables.
        - State changes to `translated`.
        - Users can revert to the `editing` state, deleting translations from `entity_translation_prod` after a warning.
     2. **Unpublished Content:**
        - Translated content is saved only in `entity_translation`.
        - State changes to `translated`.
        - Users can revert to `editing` without warnings as no content in `entity_translation_prod` needs to be deleted.

4. **Additional Behavior**
   - Switching from unpublished to published copies translated content from `entity_translation` to `entity_translation_prod`.
   - Switching from published to unpublished deletes content from `entity_translation_prod`.

## Database Schema Integration

### Translation States

The `translationState` column tracks the progress of translations. The meanings of these states are defined in the `settings` table:

```sql
INSERT INTO settings VALUES 
('translationState', '[{"value":0,"translation":[{"lang":"en", "state":"Editing"}, {"lang":"it", "state":"Modifica"}, {"lang":"es", "state":"Edición"}, {"lang":"de", "state":"Bearbeitung"}, {"lang":"nl", "state":"Bewerken"}]},
                      {"value":1,"translation":[{"lang":"en", "state":"Translatable"}, {"lang":"it", "state":"Traducibile"}, {"lang":"es", "state":"Traducible"}, {"lang":"de", "state":"Übersetzbar"}, {"lang":"nl", "state":"Vertaalbaar"}]},
                      {"value":2,"translation":[{"lang":"en", "state":"Translating"}, {"lang":"it", "state":"In traduzione"}, {"lang":"es", "state":"Traductorio"}, {"lang":"de", "state":"Übersetzen"}, {"lang":"nl", "state":"Vertalen"}]},
                      {"value":3,"translation":[{"lang":"en", "state":"Translated"}, {"lang":"it", "state":"Tradotto"}, {"lang":"es", "state":"Traducido"}, {"lang":"de", "state":"Übersetzt"}, {"lang":"nl", "state":"Vertaald"}]}]');
```

### Draft Translations Table: `*_translation`

These tables store draft translations with various states. Example structure:

```sql
CREATE TABLE document_type_translation (
    id smallint NOT NULL,
    lang character varying(10) NOT NULL,
    document character varying(250),
    description text,
    translation_date timestamp without time zone,
    translationState integer DEFAULT 0 NOT NULL,
    translated boolean DEFAULT false NOT NULL
);
```

### Production Translations Table: `*_translation_prod`

These tables store finalized, production-ready translations. Example structure:

```sql
CREATE TABLE document_type_translation_prod (
    id smallint NOT NULL,
    lang character varying(10) NOT NULL,
    document character varying(250),
    description text,
    translation_date timestamp without time zone
);
```

## Workflow Example

1. **Creating and Saving Content:**
   - User creates a new document and saves it in `document_type_translation` with state `0` (Editing).
   ```sql
   INSERT INTO document_type_translation (id, lang, document, description, translation_date, translationState, translated)
   VALUES (1, 'en', 'Passport', 'A travel document', NOW(), 0, false);
   ```

2. **Marking as Translatable:**
   - User marks the content as ready for translation, changing the state to `1` (Translatable).
   ```sql
   UPDATE document_type_translation
   SET translationState = 1
   WHERE id = 1 AND lang = 'en';
   ```

3. **Translating Content:**
   - Weblate starts translating the content, changing the state to `2` (Translating).
   ```sql
   UPDATE document_type_translation
   SET translationState = 2
   WHERE id = 1 AND lang = 'en';
   ```

4. **Finalizing Translation:**
   - Once translation is complete, the state changes to `3` (Translated), and content is marked as translated.
   ```sql
   UPDATE document_type_translation
   SET translationState = 3, translated = true
   WHERE id = 1 AND lang = 'en';
   ```

5. **Publishing Content:**
   - If the content is published, it is copied to `document_type_translation_prod`.
   ```sql
   INSERT INTO document_type_translation_prod (id, lang, document, description, translation_date)
   SELECT id, lang, document, description, translation_date
   FROM document_type_translation
   WHERE id = 1 AND lang = 'en' AND translated = true;
   ```

6. **Unpublishing Content:**
   - If the content is unpublished, it is removed from `document_type_translation_prod`.
   ```sql
   DELETE FROM document_type_translation_prod
   WHERE id = 1 AND lang = 'en';
   ```

By following this structured workflow, the MICADO platform ensures a comprehensive and manageable translation process, from initial creation to final publication, with clear states and integration with translation tools like Weblate.