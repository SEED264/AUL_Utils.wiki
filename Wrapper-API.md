## effect
```cpp
void aut::effect(lua_State *L, Parms... parms)
```
### Args
+ params : 可変長引数 obj.effectと同様

## draw
```cpp
void draw(lua_State *L, double ox = 0, double oy = 0, double oz = 0, double zoom = 1, double alpha = 1, double rx = 0, double ry = 0, double rz = 0);
```
### Args
+ ox : 相対座標X
+ oy : 相対座標Y
+ oz : 相対座標Z
+ zoom : 拡大率(1.0=等倍)
+ alpha : 不透明度(0.0=透明/1.0=不透明)
+ rx : X軸回転角度(360.0で一回転)
+ ry : Y軸回転角度(360.0で一回転)
+ rz : Z軸回転角度(360.0で一回転)

```cpp
void draw(lua_State *L, glm::dvec3 pos = glm::dvec3(0), double zoom = 1, double alpha = 1, glm::dvec3 rot = glm::dvec3(0));
```
### Args
+ pos : ox, oy, ozをまとめた `dvec` クラス
+ zoom : 拡大率(1.0=等倍)
+ alpha : 不透明度(0.0=透明/1.0=不透明)
+ rot : rx, ry, rzをまとめた `dvec` クラス

## drawpoly
```cpp
void drawpoly(lua_State *L,
              double x0, double y0, double z0, double x1, double y1, double z1,
              double x2, double y2, double z2, double x3, double y3, double z3,
              double u0 = 0, double v0 = 0, double u1 = USHRT_MAX, double v1 = 0,
              double u2 = USHRT_MAX, double v2 = USHRT_MAX, double u3 = 0, double v3 = USHRT_MAX,
              double alpha = 1);
```
### Args
+ x0,y0,z0 : 四角形の頂点0の座標
+ x1,y1,z1 : 四角形の頂点1の座標
+ x2,y2,z2 : 四角形の頂点2の座標
+ x3,y3,z3 : 四角形の頂点3の座標
+ u0,v0 : 頂点0に対応するオブジェクトの画像の座標
+ u1,v1 : 頂点1に対応するオブジェクトの画像の座標
+ u2,v2 : 頂点2に対応するオブジェクトの画像の座標
+ u3,v3 : 頂点3に対応するオブジェクトの画像の座標
+ alpha : 不透明度(0.0=透明/1.0=不透明)

```cpp
void drawpoly(lua_State *L,
              glm::dvec3 p0, glm::dvec3 p1, glm::dvec3 p2, glm::dvec3 p3,
              glm::dvec2 uv0 = glm::dvec2(0, 0), glm::dvec2 uv1 = glm::dvec2(USHRT_MAX, 0),
              glm::dvec2 uv2 = glm::dvec2(USHRT_MAX, USHRT_MAX), glm::dvec2 uv3 = glm::dvec2(0, USHRT_MAX),
              double alpha = 1);
```
### Args
+ p0 : 四角形の頂点0の座標
+ p1 : 四角形の頂点1の座標
+ p2 : 四角形の頂点2の座標
+ p3 : 四角形の頂点3の座標
+ uv0 : 頂点0に対応するオブジェクトの画像の座標
+ uv1 : 頂点1に対応するオブジェクトの画像の座標
+ uv2 : 頂点2に対応するオブジェクトの画像の座標
+ uv3 : 頂点3に対応するオブジェクトの画像の座標
+ alpha : 不透明度(0.0=透明/1.0=不透明)

## load
```cpp
template <typename... Parms>
void load(lua_State *L, Parms... parms);
```
### Args
+ params : 可変長引数 obj.loadと同様

## setfont
```cpp
template <typename... Parms>
void setfont(lua_State *L, const std::string &name, double size, Parms... parms);
```
### Args
+ name : フォント名
+ size : フォントサイズ
+ params : 可変長引数 obj.setfontと同様

## rand
```cpp
template <typename... Parms>
lua_Integer rand(lua_State *L, lua_Integer st_num, lua_Integer ed_num, Parms... parms);
```
### Args
+ st_num : 乱数の最小値
+ ed_num : 乱数の最大値
+ params : 可変長引数 obj.randと同様
### Return
生成された乱数(整数)

## setoption
```cpp
template <typename... Parms>
void setoption(lua_State *L, const std::string &name, Parms... parms);
```
### Args
+ name : オプション名
+ value : オプション値

## getoption
```cpp
lua_Integer getoption_track_mode(lua_State *L, lua_Integer value);
```
### Args
+ value	: トラックバーの番号
### Return
トラックバーの移動モード

```cpp
lua_Integer getoption_section_num(lua_State *L);
```
### Return
オブジェクトの区間の数

```cpp
const char* getoption_script_name(lua_State *L, lua_Integer value = 0, bool skip = false);
```
### Args
+ value : フィルタ効果の上下の相対位置(0は自分/マイナスは上/プラスは下)
+ skip : 無効になっているフィルタ効果をスキップするか( true=する / false<デフォルト>=しない )
### Return
スクリプト名

```cpp
bool getoption_gui(lua_State *L);
```
### Return
GUIの表示状態

```cpp
lua_Integer getoption_camera_mode(lua_State *L);
```
### Return
カメラ制御状態

```cpp
CameraParam getoption_camera_param(lua_State *L);
```
### Return
カメラのパラメータ

```cpp
bool getoption_multi_object(lua_State *L);
```
### Return
個別オブジェクトが有効か