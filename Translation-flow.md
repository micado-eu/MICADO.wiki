The following is a brief description of how the translation flow works.

# Creating content

In order to create the content, the user will be presented with a form. The parts of the form that will be translated will have a button at the end, with three possible options:
1. **editing**: this is the default option for new content. This options indicates that the user is editing the content, so it's not yet ready to be translated;
2. **translatable**: this option indicates that the content is ready for translation. This option should be chosen when the user has finished editing the content;
3. **translating**: this option is not selected by the user itself. This option will become automatically active when translatable content has been taken by Weblate and the translation is in progress.

Once the user has filled in the form, he can choose if the content should be published or not.
Finally, the content will be saved.

# Saving the content

Once the user clicks on the save button, the content will be saved on the `entity_translation` table and the content's base language will also be saved on the `entity_translation_prod` table. This will happen independently from the fact that the content is published or not. 

# Translating the content
After the content has been saved, Weblate can be called to start the translation process. Weblate looks at the `entity_translation` table and takes all the content in the `translatable` state for translation. Said content will then change its state from `translatable` to `translating`. When the translation is done, there are two options, based on if the content is published or not:
1. **the content is published**: if the content is published, Weblate will save the translated content on both the `entity_translation` and `entity_translation_prod` tables. This content will also pass into the `translated` state. Having the content into the translated state,  it is now possible for the user to return to the `editing` state. Clicking on the editing button in the form will prompt a warning, saying that going back to the editing state will delete the current translations. If the user accepts, the translations will be deleted from the `entity_translation_prod` table.
2. **the content is not published**: if the content is not published, Weblate will save the translated content only on the `entity_translation` table. This content will also pass into the `translated` state. Having the content into the translated state, it is now possible for the user to return to the `editing` state. Returning in the editing state can be done at will and without warning, since, in this case, there is no content on the `entity_translation_prod` table that must be deleted.

# Additional behaviour

To take into account the fact that the user can publish and unpublish content after its creation, we will also add the following behaviour to the published toggle:

1. **switching from unpublished to published**: when switching from unpublished to published, all the content in the `entity_translation` table with the `translated` state will be copied into the `entity_translation_prod` table;
2. **switching from published to unpublished**: when switching from published to unpublished, all the content in the `entity_translation_prod` table will be deleted.
  