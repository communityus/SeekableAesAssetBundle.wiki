Welcome to the SeekableAesAssetBundle wiki!

It is about the memory-load-friendly "read while decrypting with Stream" approach, rather than "decrypting encrypted AssetBundle once fully deployed in memory".

Using AssetBundle with AssetBundle with encryption and Using AssetBundle.LoadFromMemory is not memory-friendly
Decrypt little by little with AssetBundle.LoadStream
Streams for encryption
AssetBundle Construction
Use of encrypted AssetBundle
Impression
Related
Using AssetBundle with AssetBundle with encryption and Using AssetBundle.LoadFromMemory is not memory-friendly
DeNA ( In the future of Unity development of DeNA with a view to Unity 2018-2019 of TechCon 2019, it was introduced that it can be loaded at a relatively low load if you put It on Stream even if you encrypt AssetBundle.

In the past, encrypted AssetBundles often decrypted data once after decrypting it in memory, but this had some disadvantages because it put all the memory on the `heap.AssetBundle.LoadFromMemory(...)`

I can't leave AssetBundle expanded.
All data must be loaded before it can be used.
Memory loads on both pre-decryption and AssetBundle are not very good.
Heap Grows
This time it's an approach to avoid sole.


Decrypt little by little with AssetBundle.LoadStream
`AssetBundle.LoadFromStream( Stream )`That's it. API to load AssetBundle through .NET Stream.

While you can do a lot of things if you use it well, there are several conditions for use, and there was a property that it was troublesome to use it easily in the middle. In particular, stream. I don't think there was an encrypted Stream that CanSeek returns True, so I have to make my own.

Streams for encryption
Because I was troublesome to make my own, there was a place that I looked for. I'll copy the code just in case, but you can check the original from here.

https://gist.github.com/tsubaki/4c15f08f592fc303cce97f13c686243f

If you want to use it, you'll end up with code like the one below. Seek is possible, so it can also be used with AssetBundle.LoadFromStream.
```
void test()
{
        // bufの中身を1 ~ 255の数値で埋める
        var buf = new byte[255];
        for (byte i = 0; i < buf.Length; i++)
            buf[i] = i;

        //暗号化したデータをbaseStream に書き込む
        var uniqueSalt = new byte[16]; //** WARNING **: MUST be unique for each stream otherwise there is NO security
        var baseStream = new MemoryStream();
        var cryptor = new SeekableAesStream(baseStream, "password", uniqueSalt);
        cryptor.Write(buf, 0, buf.Length);

        //200までシークして、200から50まで復号
        // 200 ~ 250の数値がdecryptedBufferに格納される
        cryptor.Position = 200;
        var decryptedBuffer = new byte[50];
        cryptor.Read(decryptedBuffer, 0, 50);
}
```

The content is probably a block of a certain amount of memory and encryption.

Then use this to encrypt and load AssetBundle.

AssetBundle Construction
We built assetBundle with code like the one below. It's not very generic, but it's a sample. Please guess. This time I usually set it with AssetBundle Name.

I encrypt AssetBundle without thinking about the contents and save it by the name "e + assetbundle name".

```
Using UnityEngine;
Using UnityEditor;
Using System. IO (number);
Using System. Text (text);

public class assetBundleBuilder
{
    const string password   , "password" ;

    [MenuItem("Assets/Build) )]
    static void build()
    {
        // Build assetBundle
        var exportPath , Application. streamingAssetsPath;
        Directory . CreateDirectory(exportPath));
        var manifest  , BuildPipeline. BuildAssetBundles(
            exportPath, 
            BuildAssetBundleOptions. ChunkAstedCompression, 
            BuildTarget . Standalone Windows64);

        // Get the AssetBundle list generated from the manifest and encrypt it all
        foreach ( var name in manifest.  GetAllAssetBundles())
        {
            // UniqueSalt needs to be unique for each Stream!!
            // This time I set the AssetBundle name.
            var uniqueSalt   UTF8. GetBytes(name));

            // Encrypt and write to a file
            var data , File. ReadAllBytes( . . . . . . . . . . . .. . . . . . . . .. .  streamingAssetsPath. . . .. . . . . . . . . . . . . . . . . . . . . . .. );
            using (var baseStream  , new FileStream( . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ..  streamingAssetsPath,/e  OpenOrCreate))
            {
                var cryptomor - new SeekableAesStream(baseStream, password, uniqueSalt));
                crypor . Write (data, 0, data.  Length (album));
            }
        }
    }
}
```
The compression format of AssetBundle always uses "LZ4 (ChunkHedCompression)" or "UncompressedAssetBundle". If nothing is specified, LZMA is used and fully expanded into memory.

Use of encrypted AssetBundle
Decrypt and load assetBundle. Of course, the password and solt must use the same encrypted value.

```
Using System. Collection (number);
Using UnityEngine;
Using System. IO (number);
Using System. Text (text);

public class LoadAssetbundle : MonoBehaviour 
{
    AssetBundle bundle;
    FileStream filestream ;

    const string password   , "password" ;

    void OnEnable()
    {
        // Get the encrypted AssetBundle
        fileStream , new FileStream( . . . . . . . . . . . . . . . . . . . . . . . . . . ..  streamingAssetsPath,/esprite" , FileMode. Open ();
        var uniqueSalt   UTF8. GetBytes( "sprite");  // Generate solt with AssetBundle name

        // Loading AssetBundle while decrypting with Stream
        var uncryptor  - new SeekableAesStream(fileStream, password, uniqueSalt ));
        bundle -  AssetBundle. LoadFromStream(uncryptor);
    }

    Private IEnumerator Start()
    {
        // Loads just like regular AssetBundles
        var request ,  bundle. LoadAssetAsync<Sprite>( "01" );
        yield return request;

        GetComponent<SpriteRenderer>().  sprite  , request , and so on  asset as Sprite;
    }

    private void  OnDisable()
    {
        bundle . Unload(true));
        fileStream . Close () T:System.();
    }
}
```

As I wrote above, this approach is memory-friendly compared to LoadFromMemory. When I tried encrypting, AssetBundle, and decrypting a total of about 120MB of Texture, I could hardly increase the memory of the Reserved Mono.

Impression
I used encryption this time, but if it's just motivation like "I don't want to see the contents of AssetBundle easily", I think there's an easier way to do it. I think that it becomes difficult to hack the asset casually only by encryption of only the first block or the contents of the buffer a little. This area is likely to be a consultation with labor.

Next, I want to combine it with Addressable.

Related
Description of LoadFromStream