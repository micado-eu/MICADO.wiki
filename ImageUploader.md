# ImageUploader

In the PA and CSO applications there is an ImageUploader.vue component. This component allows to select a single file and upload it to the backend, returning the URL of the image upon completion. This component is used for example in the GlossaryEditor to upload images.  
This component has no props.  
This component emits the following events:
- onUpload: Emitted when the uploads completes without errors. Returns the URL of the uploaded image.
- onError: Emitted when there is an error in the upload. Returns the error thrown.
- onCancel: Emitted when the user cancelled the upload. Returns the error thrown.

## imageUpload.js mixin

The ImageUploader uses the imageUpload.js mixin to perform the uploads and cancelations of uploads. It has the following methods:
- uploadImage(file, onUploadProgressFn = null): Uploads the image passed in the *file* argument. Returns the upload image's URL. onUploadProgressFn argument passes a function to execute on the onUploadProgress axios event to handle progress events. Check axios documentation (onUploadProgress) for more information about this event.
- cancel(): Cancels the on progress upload.
- isCancel(error): Returns true if the error passed as argument is the result of a cancelation event.