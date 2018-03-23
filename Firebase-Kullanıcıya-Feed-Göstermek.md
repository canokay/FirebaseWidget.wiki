## 1. Feed Post Tasarımı
### 1. Yeni post için Layout ekle. 
res > New > New Resource File > custom_view.xml 
### 2. Bu custom_view.xml içine Post tasarımı yap.
1. TextView ID= username
2. ImageView ID=  height: 200dp sabit vb tasarım.
3. TextView ID= commentText
* LinearLayout layout_height= wrap_content yaprasak height içerideki nesneler kadar olur.

## PostClass.java yarat.

``` java
public class PostClass extends ArrayAdapter<String> {

    private final ArrayList<String> useremail;
    private final ArrayList<String> userImage;
    private final ArrayList<String> userComment;
    private final Activity context;


    public PostClass(ArrayList<String> useremail, ArrayList<String> userImage, ArrayList<String> userComment, Activity context) {
        super(context, R.layout.custom_view,useremail);
        this.useremail = useremail;
        this.userImage = userImage;
        this.userComment = userComment;
        this.context = context;
    }
``` 

## Posta Verileri getirmek 
``` java
@NonNull
    @Override
    public View getView(int position, @Nullable View convertView, @NonNull ViewGroup parent) {

        LayoutInflater layoutInflater = context.getLayoutInflater();
        View customView = layoutInflater.inflate(R.layout.custom_view,null,true);

        TextView useremailText = (TextView) customView.findViewById(R.id.username);
        TextView commentText = (TextView) customView.findViewById(R.id.commentText);
        ImageView imageView = (ImageView) customView.findViewById(R.id.imageView2);

        useremailText.setText(useremail.get(position));
        commentText.setText(userComment.get(position));
        Picasso.with(context).load(userImage.get(position)).into(imageView);

        return customView;
    }
}
``` 

***
## Firebaseden Dataları getirmek

``` java
        TextView useremailText = (TextView) customView.findViewById(R.id.username);
        TextView commentText = (TextView) customView.findViewById(R.id.commentText);
        ImageView imageView = (ImageView) customView.findViewById(R.id.imageView2);
``` 

## custom_view.xml 'deki ID'lere göndermek:
``` java
        useremailText.setText(useremail.get(position));
        commentText.setText(userComment.get(position));
``` 
### Resim gönstermek:
* Resim urldeki dosyaya gidip download edip gösterilir. Bunun için Picasso kullanılabilir.
### Picasso Android Kurulumu:

build.gradle (Module: app) dependens'a bu kodu ekle
http://square.github.io/picasso/

MAVEN
``` 
<dependency>
  <groupId>com.squareup.picasso</groupId>
  <artifactId>picasso</artifactId>
  <version>2.71828</version>
</dependency>
``` 
GRADLE
``` 
implementation 'com.squareup.picasso:picasso:2.71828'
``` 
* Kurulum tamamlandıktan sonra PostClass.java'ya şu Picasso kodunu ekleyin.

``` java
       
        Picasso.with(context).load(userImage.get(position)).into(imageView);

``` 
daha sonra return'ü customView'a bağlayın.

``` java
       
        return customView;
``` 

***

## Verileri Firebaseden Çekmek

### getDataFromFirebase() Metodu
``` java
 protected void getDataFromFirebase() {

        DatabaseReference newReference = firebaseDatabase.getReference("Posts");
        newReference.addValueEventListener(new ValueEventListener() {
            @Override
            public void onDataChange(DataSnapshot dataSnapshot) {

                for (DataSnapshot ds : dataSnapshot.getChildren()) {

                    HashMap<String, String> hashMap = (HashMap<String, String>) ds.getValue();
                    useremailsFromFB.add(hashMap.get("useremail"));
                    userimageFromFB.add(hashMap.get("downloadurl"));
                    usercommentFromFB.add(hashMap.get("comment"));
                    adapter.notifyDataSetChanged();
                }
            }
``` 
``` java
 for (DataSnapshot ds : dataSnapshot.getChildren()) {

                    HashMap<String, String> hashMap = (HashMap<String, String>) ds.getValue();
                    useremailsFromFB.add(hashMap.get("useremail"));
                    userimageFromFB.add(hashMap.get("downloadurl"));
                    usercommentFromFB.add(hashMap.get("comment"));
                    adapter.notifyDataSetChanged();
                }
``` java

Yukarıdaki for döngüsü Firebasedeki datalar kadar döner.
HashMAp ile string datalar gelir.
