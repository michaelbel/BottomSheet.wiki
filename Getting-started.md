## BottomSheet library installation:

**1.** Add a dependency to your `build.gradle` file:

Gradle:
```gradle
dependencies {
    implementation 'org.michaelbel:bottomsheet:1.1.6'
}
```

**2.** Create dialog and show him:
```java
private void showDialog() {

    int[] items = new int[] {
        R.string.share,
        R.string.upload,
        R.string.copy,
        R.string.print
    };

    int[] icons = new int[] {
        R.drawable.ic_share,
        R.drawable.ic_upload,
        R.drawable.ic_copy,
        R.drawable.ic_print
    };

    BottomSheet.Builder builder = new BottomSheet.Builder(context);
    builder.setTitle(R.string.dialog_title);
    builder.setItems(items, icons, new DialogInterface.OnClickListener() {
        @Override
        public void onClick(DialogInterface dialog, int which) {
            // your code...
        }
    });
    builder.show();
}
```