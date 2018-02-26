```java
import org.michaelbel.bottomsheet.BottomSheet;
import org.michaelbel.bottomsheet.BottomSheetCallback;
import org.michaelbel.bottomsheet.Utils;
```
```java
BottomSheet.Builder builder = new BottomSheet.Builder(context);
```

### Set Title
```java

String text = "myTitle";
CharSecuence text = "myTitle";
int text = R.string.my_title;

builder.setTitle(text);
```
And TextView getter:
```java
builder.getTitleTextView();
```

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