### Firebase Stronge dosya

###UploadActivity.java ya yol eklemek.
``` java
 UUID uuid = UUID.randomUUID();
                String uuidString = uuid.toString();

                myRef.child("Posts").child(uuidString).child("useremail").setValue(userEmail);
                myRef.child("Posts").child(uuidString).child("comment").setValue(userComment);
                myRef.child("Posts").child(uuidString).child("downloadurl").setValue(downloadURL);

                Toast.makeText(getApplicationContext(),"Post Shared",Toast.LENGTH_LONG).show();

                Intent intent = new Intent(getApplicationContext(), FeedActivity.class);
                startActivity(intent);

```
1. Yukarıdaki kod Posts klasörünün içine chile açar ve useremail valuesine userEmail kaydeder.
2. Yukarıdaki kod Posts klasörünün içine chile açar ve comment valuesine userComment kaydeder.
3. Yukarıdaki kod Posts klasörünün içine chile açar ve downloadurl valuesine dowloadURL kaydeder.

### Toast ile Başarıyla Paylaşıldı yazdırmak.
``` java
Toast.makeText(getApplicationContext(),"Post Shared",Toast.LENGTH_LONG).show();
``` 
### İşlem tamamlandı. FeedActivity intentine göndermek.
``` java
 Intent intent = new Intent(getApplicationContext(), FeedActivity.class);
                startActivity(intent);
``` 

