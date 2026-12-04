# testing-app-practice

## 概要
COACHTECH 教材 Tutorial 10-5「テスト ハンズオン演習」で作成した成果物です。
Laravel のテスト機能を使って、ユーザー作成機能のテストコードを２つ（ユーザー作成テストとメールアドレス重複テスト）作成しました。

## 使用技術
- PHP 8.2.36
- Laravel 10.50.5
- PHPUnit（テスト）
- Eloquent / Factory

## 学んだこと
- 大きく分けて2種類のテストに分類される、Featureテストと Unitテストの違いと使い分け方について学びました。 
- データベースを使うテストでは、RefreshDatabase トレイとを使って、テスト用データベースをリセットすることを学びました。
- assertDatabaseHas() やexpectException()を使ったアサーションの使い方について学びました。

## 動作確認
２つのテストを実装後、（sail artisan test --filter UserTest）を実行し、
 PASS  Tests\Feature\UserTest
  ✓ user can register                                                                                                                              0.63s  
  ✓ email must be unique                                                                                                                           0.02s  

  Tests:    2 passed (2 assertions)
  Duration: 0.75s

  ２つのテストともに緑色のPASSという結果が出たことを確認しました。
