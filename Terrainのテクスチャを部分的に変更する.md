# 参考
 
 とりあえず参考資料を並べておこう
 
ここらへんかな  
https://forum.unity.com/threads/terrain-texture-defined-by-script.90272/

```csharp
using UnityEngine;
using System.Collections;
 
public class TerrainTerraforming : MonoBehaviour {
    private float[,,] alphaData;
    private TerrainData tData;
    private float percentage;
   
    private const int DESERT    = 0; //These numbers depend on the order in which
    private const int GRASS     = 1; //the textures are loaded onto the terrain
   
    void Start() {
        tData = Terrain.activeTerrain.terrainData;
       
        alphaData = tData.GetAlphamaps(0, 0, tData.alphamapWidth, tData.alphamapHeight);
       
        SetPercentage(0);
    }
   
    public void SetPercentage(double perc){
        percentage = (float) perc /100f;
       
        for(int y=0; y<tData.alphamapHeight; y++){
            for(int x = 0; x < tData.alphamapWidth; x++){
                alphaData[x, y, DESERT] = 1 - percentage;
                alphaData[x, y, GRASS] = percentage;
            }
        }
       
        tData.SetAlphamaps(0, 0, alphaData);
    }
}
```
 
更にはここも  
http://kazumalab.hatenablog.com/entry/2017/04/25/002946#terrainDataSetAlphamaps-int-int-float%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89
 
これもいいかな  
https://naichilab.blogspot.com/2014/01/UnityTerrainGoogleMap.html