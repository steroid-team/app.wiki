I did a small bit of research on what would be the best way to integrate it. First of all here are the relevant links I used:
- https://www.quora.com/What-is-the-best-way-to-store-images-in-Android-Studio-I-read-that-SQLite-is-a-bad-option-So-what-other-methods-will-let-me-store-the-images-and-retrieve-them-when-wanted-I-am-trying-to-make-a-quiz-app-with-pictures
- https://developer.android.com/training/data-storage
- https://developer.android.com/training/camera/photobasics#java (more emphasis on file storage)

From what I read, images should be stored in the filesystem, preferably in the shared (media) storage, and not in the private app-specific location.

The implementation I imagine to do this would be to have no change to the Note data class, and instead having one of our Database implementations provide the file path to the image whenever it is requested. The application would be able to load the image using that.
The Database providing that would be the local cache (which should be VolatileDatabase I guess).
For that it would use an attribute like: `HashMap<UUID, String> noteImages`, the String representing the filepath.
The Firebase database would allow uploading images, and downloading them in the local filesystem when necessary.
There might be a need for some synchronization as well when the local cache is implemented but it should be no different than for other features.