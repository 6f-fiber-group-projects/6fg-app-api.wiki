# endpoints

## /user

  | 目的 | エンドポイント | メソッド |
  | --- | --- | --- |
  | ユーザー一覧 | /users | GET |
  | ユーザーの新規登録 | /users | POST |
  | 特定ユーザーの情報取得 | /users/:id | GET |
  | 特定ユーザーの情報更新 | /users/:id | PUT or PATCH |
  | 特定ユーザーの情報削除 | /users/:id | DELETE |

## /authority

  | 目的 | エンドポイント | メソッド |
  | --- | --- | --- |
  | 権限一覧 | /authority | GET |

## /auth

  | 目的 | エンドポイント | メソッド |
  | --- | --- | --- |
  | ベーシック認証 | /auth | POST |
  | OAuth | /auth/oauth | POST |

## /equipment

  | 目的 | エンドポイント | メソッド |
  | --- | --- | --- |
  | 実験装置ー一覧 | /equipments | GET |
  | 実験装置の新規登録 | /equipments | POST |
  | 特定実験装置の情報取得 | /equipments/:id | GET |
  | 特定実験装置の情報更新 | /equipments/:id | PUT or PATCH |
  | 特定実験装置の情報削除 | /equipments/:id | DELETE |
  | 特定実験装置の予約情報の取得 | /equipments/:id/reservation | GET |
  | 特定実験装置の新規予約 | /equipments/:id/reservation | POST |
  | 特定実験装置の予約情報の変更 | /equipments/:id/reservation | PUT or PATCH |
  | 特定実験装置の予約の削除 | /equipments/:id/reservation | DELETE |
  | 特定実験装置の使用状況の取得 | /equipments/:id/status | GET |
  | 特定実験装置の使用状況の変更 | /equipments/:id/status | PUT or PATCH |
  | 特定実験装置ページへ遷移するQRコードの取得 | /equipments/:id/qrcode | GET |

## /reservation

  | 目的 | エンドポイント | メソッド |
  | --- | --- | --- |
  | 実験装置の予約 | /reservation/equipment | POST |
  | 実験装置予約情報の取得 | /reservation/equipment/reservationId | GET |
  | 実験装置予約情報の変更 | /reservation/equipment/reservationId | PUT or PATCH |
  | 実験装置予約情報の削除 | /reservation/equipment/reservationId | DELETE |
