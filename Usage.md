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
builder.setTitle();
```

### Change content type
```java
builder.setContentType(BottomSheet.LIST);
builder.setContentType(BottomSheet.GRID);
```