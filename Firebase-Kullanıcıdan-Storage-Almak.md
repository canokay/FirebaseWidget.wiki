## 1. AndroidManifest.xml den Storage İçin izin almak
` <manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.atilsamancioglu.firebaseinstagram"> ` bloğunun içerisine uses-permission izin kodlarını yazın.

``` xml
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"></uses-permission>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"></uses-permission>
    <uses-permission android:name="android.permission.INTERNET"></uses-permission>
```

## 2. UploadActivity.java
### Gerekli Tanıtımlar
``` java
public class UploadActivity extends AppCompatActivity {

    EditText commentText;
    ImageView imageView;
    FirebaseDatabase firebaseDatabase;
    DatabaseReference myRef;
    private FirebaseAuth mAuth;
    private FirebaseAuth.AuthStateListener mAuthListener;
    private StorageReference mStorageRef;
    Uri selected;
```
### Kullanıcıdan storage verileri almak için izin almak
``` java

        if (checkSelfPermission(Manifest.permission.READ_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED){
            requestPermissions(new String[] {Manifest.permission.READ_EXTERNAL_STORAGE},1);
        } else {
            Intent intent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
            startActivityForResult(intent,2);
        }
```
### Kullanıcı izni yok istedikten sonra verme kodu 
``` java
      public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {

        if (requestCode == 1) {
            if (grantResults.length>0 && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                Intent intent = new Intent(Intent.ACTION_PICK, MediaStore.Images.Media.EXTERNAL_CONTENT_URI);
                startActivityForResult(intent,2);
            }
        }
```

### İzinleri aldıktan sonra Storage Almak
``` java
 @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {

        if (requestCode == 2 && resultCode == RESULT_OK && data != null) {

            selected = data.getData();

            try {
                Bitmap bitmap = MediaStore.Images.Media.getBitmap(this.getContentResolver(), selected);
                imageView.setImageBitmap(bitmap);
            } catch (IOException e) {
                e.printStackTrace();
            }

        }
```
## 4. Firebase Console üzerinden Storage'dan images folder'ını yaratın.

## 5. Android Studio Firebase Tool'una gelin ve Realtime Database "Add the Realtime Dataase on your app" e basıp, kurun.

##6. 
``` java
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_upload);

        commentText = (EditText) findViewById(R.id.commentText);
        imageView = (ImageView) findViewById(R.id.imageView);
        firebaseDatabase = FirebaseDatabase.getInstance();
        myRef = firebaseDatabase.getReference();
        mAuth = FirebaseAuth.getInstance();
        mStorageRef = FirebaseStorage.getInstance().getReference();
    }
```
### 7. Upload Metodu
``` java
public void upload(View view){

        UUID uuidImage = UUID.randomUUID();

        String imageName = "images/"+uuidImage+".jpg";

        StorageReference storageReference = mStorageRef.child(imageName);

        storageReference.putFile(selected).addOnSuccessListener(new OnSuccessListener<UploadTask.TaskSnapshot>() {
            @SuppressWarnings("VisibleForTests")
            @Override
            public void onSuccess(UploadTask.TaskSnapshot taskSnapshot) {

                String downloadURL = taskSnapshot.getDownloadUrl().toString();

                FirebaseUser user = mAuth.getCurrentUser();
                String userEmail = user.getEmail().toString();
                String userComment = commentText.getText().toString();

               

            }
        }).addOnFailureListener(new OnFailureListener() {
            @Override
            public void onFailure(@NonNull Exception e) {
                Toast.makeText(getApplicationContext(),e.getLocalizedMessage().toString(),Toast.LENGTH_LONG).show();
            }
        });

    }

```

***
# Faydalı Yazılar:
## Random String
Random String ID kodu: `UUID uuidImage = UUID.randomUUID(); `
### Random String Dosyalama Örneği:
#### UploadActivity.java
``` java
UUID uuidImage = UUID.randomUUID();

        String imageName = "images/"+uuidImage+".jpg";

        StorageReference storageReference = mStorageRef.child(imageName);
```

## putFile ile Storage yolu kaydetme (Kullanıcı adı ve yorumu alır post yapar)

``` java
  storageReference.putFile(selected).addOnSuccessListener(new OnSuccessListener<UploadTask.TaskSnapshot>() {
            @SuppressWarnings("VisibleForTests")
            @Override
            public void onSuccess(UploadTask.TaskSnapshot taskSnapshot) {

                String downloadURL = taskSnapshot.getDownloadUrl().toString();

                FirebaseUser user = mAuth.getCurrentUser();
                String userEmail = user.getEmail().toString();
                String userComment = commentText.getText().toString();
             
            }
        }).addOnFailureListener(new OnFailureListener() {
            @Override
            public void onFailure(@NonNull Exception e) {
                Toast.makeText(getApplicationContext(),e.getLocalizedMessage().toString(),Toast.LENGTH_LONG).show();
            }
        });
```

