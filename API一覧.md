<p><strong>シェフ関連API</strong></p>

| エンドポイント                                       | メソッド | 説明                                      |
|----------------------------------------------------|--------|-------------------------------------------|
| /api/popular-chefs                                  | GET    | 直近3日間の獲得フォロワー数の上位10人の注目のシェフを取得します。 |
| /api/chefs                                          | GET    | シェフ一覧を取得します。                              |
| /api/chefs                                          | POST   | 新しいシェフを作成します。                             |
| /api/chefs/:id                                      | GET    | 指定したIDのシェフを取得します。                          |
| /api/chefs/:id                                      | PUT    | 指定したIDのシェフを更新します。                          |
| /api/chefs/:id                                      | DELETE | 指定したIDのシェフを削除します。                          |
| /api/chefs/:chefId/links                            | GET    | 指定したシェフIDのリンク一覧を取得します。                   |
| /api/chefs/:chefId/links                            | POST   | 指定したシェフIDに新しいリンクを追加します。                  |
| /api/chefs/:chefId/links/:id                        | GET    | 指定したシェフIDのリンクを取得します。                      |
| /api/chefs/:chefId/links/:id                        | PUT    | 指定したシェフIDのリンクを更新します。                      |
| /api/chefs/:chefId/links/:id                        | DELETE | 指定したシェフIDのリンクを削除します。                      |
| /api/follows                                        | GET    | フォロー一覧を取得します。                               |
| /api/follows                                        | POST   | 新しいフォローを作成します。                              |
| /api/follows/:id                                    | GET    | 指定したIDのフォローを取得します。                          |
| /api/follows/:id                                    | DELETE | 指定したIDのフォローを解除します。                          |

<p><strong>マイレシピ関連API</strong></p>


| エンドポイント                         | メソッド | 説明                                                    |
| -------------------------------------- | -------- | ------------------------------------------------------- |
| /api/recipes                           | GET      | レシピ一覧を取得します。                                |
| /api/recipes                           | POST     | 新しいレシピを作成します。                              |
| /api/recipes/:id                       | GET      | 指定したIDのレシピを取得します。                        |
| /api/recipes/:id                       | PUT      | 指定したIDのレシピを更新します。                        |
| /api/recipes/:id                       | DELETE   | 指定したIDのレシピを削除します。                        |
| /api/recipes/:recipeId/ingredients     | GET      | 指定したレシピIDの材料一覧を取得します。                |
| /api/recipes/:recipeId/ingredients     | POST     | 指定したレシピIDに新しい材料を追加します。              |
| /api/recipes/:recipeId/ingredients/:id | GET      | 指定したレシピIDの材料を取得します。                    |
| /api/recipes/:recipeId/ingredients/:id | PUT      | 指定したレシピIDの材料を更新します。                    |
| /api/recipes/:recipeId/ingredients/:id | DELETE   | 指定したレシピIDの材料を削除します。                    |
| /api/recipes/:recipeId/steps           | GET      | 指定したレシピIDの作り方一覧を取得します。              |
| /api/recipes/:recipeId/steps           | POST     | 指定したレシピIDに新しい作り方を追加します。            |
| /api/recipes/:recipeId/steps/:id       | GET      | 指定したレシピIDの作り方を取得します。                  |
| /api/recipes/:recipeId/steps/:id       | PUT      | 指定したレシピIDの作り方を更新します。                  |
| /api/recipes/:recipeId/steps/:id       | DELETE   | 指定したレシピIDの作り方を削除します。                  |
| /api/recipes/:recipeId/images          | GET      | 指定したレシピIDの画像一覧を取得します。                |
| /api/recipes/:recipeId/images          | POST     | 指定したレシピIDに新しい画像を追加します。              |
| /api/recipes/:recipeId/images/:id      | GET      | 指定したレシピIDの画像を取得します。                    |
| /api/recipes/:recipeId/images/:id      | PUT      | 指定したレシピIDの画像を更新します。                    |
| /api/recipes/:recipeId/images/:id      | DELETE   | 指定したレシピIDの画像を削除します。                    |
| /api/recipes/:recipeId/links           | GET      | 指定したレシピIDのリンク一覧を取得します。              |
| /api/recipes/:recipeId/links           | POST     | 指定したレシピIDに新しいリンクを追加します。            |
| /api/recipes/:recipeId/links/:id       | GET      | 指定したレシピIDのリンクを取得します。                  |
| /api/recipes/:recipeId/links/:id       | PUT      | 指定したレシピIDのリンクを更新します。                  |
| /api/recipes/:recipeId/links/:id       | DELETE   | 指定したレシピIDのリンクを削除します。                  |
| /api/trending-recipes                  | GET      | 直近3日間の獲得お気に入り数の上位10レシピを取得します。 |
| /api/recent-recipes                    | GET      | フォローしているシェフの新着レシピを取得します。        |
| /api/chefs/:chefId/recipes                          | GET    | 指定したシェフIDのレシピ一覧を取得します。                   |
| /api/recipes/:recipeId/favorite                     | GET    | 指定したレシピIDのお気に入り情報を取得します。                |
| /api/recipes/:recipeId/favorite                     | POST   | 指定したレシピIDをお気に入りに追加します。                   |
| /api/recipes/:recipeId/favorite                     | DELETE | 指定したレシピIDのお気に入りを解除します。                   |


<p><strong>買い物リスト関連API</strong></p>

| エンドポイント                                       | メソッド | 説明                                      |
|----------------------------------------------------|--------|-------------------------------------------|
| /api/shopping-memos                                 | GET    | 買い物自分メモ一覧を取得します。                          |
| /api/shopping-memos                                 | POST   | 新しい買い物自分メモを作成します。                         |
| /api/shopping-memos/:id                             | GET    | 指定したIDの買い物自分メモを取得します。                     |
| /api/shopping-memos/:id                             | PUT    | 指定したIDの買い物自分メモを更新します。                     |
| /api/shopping-memos/:id                             | DELETE | 指定したIDの買い物自分メモを削除します。                     |
| /api/shopping-lists                                 | GET    | 買い物リスト一覧を取得します。                            |
| /api/shopping-lists                                 | POST   | 新しい買い物リストを作成します。                           |
| /api/shopping-lists/:id                             | GET    | 指定したIDの買い物リストを取得します。                       |
| /api/shopping-lists/:id                             | PUT    | 指定したIDの買い物リストを更新します。                       |
| /api/shopping-lists/:id                             | DELETE | 指定したIDの買い物リストを削除します。                       |

