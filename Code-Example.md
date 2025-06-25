To use **Sanctum**, you first need to define a *Scoped Entity*. You can use it without one, but you'll miss out on 90% of the features.

Here's an example for an entity called `Video`:

```java
public class Video implements ScopedEntity {

    public final long   id;
    public       String title;
    public       String description;

    public Video(long id) {

        this.id = id;
    }

    @Override
    public String getScopedName() {

        // It is often recommended to use the entity's id as scoped name, as it ensure uniqueness.
        return String.valueOf(this.id);
    }

}
```

Now we can work on our library, here's an example:

```java

public class ExampleLibrary extends Sanctum {

    public static final FileStore DOWNLOAD_STORE  = new RawStorage("downloads");
    public static final FileStore THUMBNAIL_STORE = new ScopedFileStorage("thumbnails", Video.class, "jpg");
    public static final FileStore CONTENT_STORE   = new ScopedDirectoryStorage("content", Video.class);

    public ExampleLibrary() {

        // This will create the 'data' folder in your working directory.
        super(Path.of("data"));
        this.registerStore(DOWNLOAD_STORE, StorePolicy.PRIVATE);
        this.registerStore(THUMBNAIL_STORE, StorePolicy.OVERWRITE);
        this.registerStore(CONTENT_STORE, StorePolicy.FULL_SWAP);
    }
}

```

As you can see, in this example, we are declaring and registering 3 different file stores:

* `downloads`
  * It's a raw store, which means its content is unstructured.
  * It's registered using the `private` policy; it will not be usable within an isolation session.
* `thumbnails`
  * It's a file scoped store, which means each `Video` entity will be matched one-to-one to a file with the `jpg` extension.
  * It's registered using the `overwrite` policy; it means that the file will be overwritten with new content when available.
* `content`
  * It's a directory scoped store, which mean each `Video` entity will have its own directory within this store. The content of such scoped directories is unstructured (consider it as a raw store at that point)
  * It's registered using the `full swap` policy; it means that the each folder used in the isolation session will **completely** replace the original directories. Committing an empty directory this way completely remove all its content in the library.

Now we can work with our store anywhere in our application ! Let's write a small helper method into our `ExampleLibrary` class which accept an input stream that will write a thumbnail into the library for a video:

```java
public void setThumbnail(Video video, InputStream stream) throws IOException {

    // We create the access scope we'll need into our isolation session.
    AccessScope scope = new AccessScope(THUMBNAIL_STORE, video);

    try (IsolationSession session = this.createIsolation(scope)) {

        // We first ask 'where' we should write our file.
        Path destination = session.resolve(scope);

        // We write our content to it
        Files.copy(stream, destination, StandardCopyOption.REPLACE_EXISTING);

        // and we commit it to the library
        session.commit();
    }
}
```

If an error occurs while writing the file, the try-with-resource block will exit and discard our isolation session, leaving our files completely untouched. If the writing succeed, the file will be definitively written in our library (by calling `commit`)

If you end up not using the try-with-resource syntax, do not forget to call the `close()` method on the isolation session, this will discard its content from the disk and release any access scope that was claimed by it, whether you call `commit()` or not. 