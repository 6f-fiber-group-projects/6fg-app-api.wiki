# endpoints

## /user

  | 目的 | エンドポイント | メソッド | 権限 |
  | --- | --- | --- | --- |
  | ユーザー一覧 | /users | GET | viewer/admin |
  | ユーザーの新規登録 | /users | POST | viwer/admin |
  | 特定ユーザーの情報取得 | /users/:id | GET | viewer(自分のユーザーIDのみ)/admin |
  | 特定ユーザーの情報更新 | /users/:id | PUT or PATCH | viewer(自分のユーザーIDのみ)/admin |
  | 特定ユーザーの情報削除 | /users/:id | DELETE | viewer(自分のユーザーIDのみ)/admin |

## /authority

  | 目的 | エンドポイント | メソッド | 権限 |
  | --- | --- | --- | --- |
  | 権限一覧 | /authority | GET | viwer/admin |

## /auth

  | 目的 | エンドポイント | メソッド | 権限 |
  | --- | --- | --- | --- |
  | 認証 | /auth | POST | viwer/admin |
  | OAuth | /auth/oauth | POST | viwer/admin |

## /equipment

  | 目的 | エンドポイント | メソッド | 権限 |
  | --- | --- | --- | --- |
  | 実験装置ー一覧 | /equipments | GET | viwer/admin |
  | 実験装置の新規登録 | /equipments | POST | admin |
  | 特定実験装置の情報取得 | /equipments/:id | GET | viwer/admin |
  | 特定実験装置の情報更新 | /equipments/:id | PUT or PATCH | admin |
  | 特定実験装置の情報削除 | /equipments/:id | DELETE | admin |
  | 特定実験装置の使用状況の変更 | /equipments/:id/status | PUT or PATCH | viewer(自分のユーザーIDのみ)/admin |
  | 特定実験装置ページへ遷移するQRコードの取得 | /equipments/:id/qrcode | GET | viwer/admin |

## /reservation

  | 目的 | エンドポイント | メソッド | 権限 |
  | --- | --- | --- | --- |
  | 実験装置の予約 | /reservation/equipment | POST | viwer/admin |
  | 実験装置予約情報の取得 | /reservation/equipment/:reservationId | GET | viwer/admin |
  | 実験装置予約情報の変更 | /reservation/equipment/:reservationId | PUT or PATCH | viewer(自分のユーザーIDのみ)/admin |
  | 実験装置予約情報の削除 | /reservation/equipment/:reservationId | DELETE | viewer(自分のユーザーIDのみ)/admin |
