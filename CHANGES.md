# fbtft of yusuke

## fbtft_mkdirty()

描画の仕方によっては `fbtft_mkdirty()` の引数 `y` が `-1` で呼び出される。
この時、最下段 1 行だけが無効化指定されずベタ塗りができないなどのバグが出たので、
`height` の計算箇所を修正した。

```
--- a/fbtft-core.c
+++ b/fbtft-core.c
@@ -453,7 +453,7 @@ void fbtft_mkdirty(struct fb_info *info, int y, int height)
 	/* special case, needed ? */
 	if (y == -1) {
 		y = 0;
-		height = info->var.yres - 1;
+		height = info->var.yres;
 	}
 
 	/* Mark display lines/area as dirty */

```