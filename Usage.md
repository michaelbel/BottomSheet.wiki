```java
import org.michaelbel.bottomsheet.BottomSheet;
import org.michaelbel.bottomsheet.BottomSheetCallback;
import org.michaelbel.bottomsheet.Utils;
```
```java
BottomSheet.Builder builder = new BottomSheet.Builder(context);
```
***
### Set Title
CharSequence, String and resurce int types.
```java
builder.setTitle("My title");
builder.setTitle(R.string.my_title);
```
And title textView getter:
```java
builder.getTitleTextView().setText("Any my text");
builder.getTitleTextView().setLinex(2);
```
***
### Set Items

### Set CustomView

### Change content type
```java
builder.setContentType(BottomSheet.LIST);
builder.setContentType(BottomSheet.GRID);
```

### Set Title text color

### Set Items text color

### Set Background color

### Set Icons color

### Set Item selector

### Set Full width

### Set Cell height

### Set Dividers

### Set Title multiline

### Set Dark theme

### Set Window dimming

### Set Callback

### Show

```java
builder.show();
```