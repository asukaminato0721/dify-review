# Backtest

917 chunks (a file's hunks, judged together as review does). Positives: chunks the reviewer commented on, labelled in `backtest/labels.toml`. Negatives: chunks in the final diff of the merged pull requests those comments come from. *hits*: positives the rule would have commented on; *fix*: of those, with the labelled option; *noise*: negatives without the rule's hint pattern it would have commented on; *tolerated*: negatives that do contain the pattern (the reviewer let it through at the time) it would have commented on. Precision and the suggestion (max F0.5) count noise only.

## avoid-cast

17 positives (0 outside the rule's paths), 357 negatives, 0 live comments judged wrong; threshold now 0.35, suggested 0.35.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 17/17 | 100% | 0 | 100% | 3 |
| 0.35 | 17/17 | 100% | 0 | 100% | 3 |
| 0.40 | 16/17 | 100% | 0 | 100% | 3 |
| 0.45 | 16/17 | 100% | 0 | 100% | 3 |
| 0.50 | 16/17 | 100% | 0 | 100% | 3 |
| 0.55 | 16/17 | 100% | 0 | 100% | 3 |
| 0.60 | 15/17 | 100% | 0 | 100% | 3 |
| 0.65 | 15/17 | 100% | 0 | 100% | 2 |
| 0.70 | 15/17 | 100% | 0 | 100% | 2 |
| 0.75 | 15/17 | 100% | 0 | 100% | 2 |
| 0.80 | 15/17 | 100% | 0 | 100% | 2 |
| 0.85 | 14/17 | 100% | 0 | 100% | 2 |
| 0.90 | 13/17 | 100% | 0 | 100% | 2 |
| 0.95 | 12/17 | 100% | 0 | 100% | 2 |

Tolerated: pattern present, reviewer let it through (3):

- https://github.com/langgenius/dify/pull/37950/files api/tests/unit_tests/controllers/openapi/test_contract.py `@@ -5,6 +5,7 @@`
- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/controllers/console/workspace/test_members.py `@@ -1,9 +1,14 @@`
- https://github.com/langgenius/dify/pull/39822/files api/extensions/ext_application_services.py `@@ -0,0 +1,44 @@`

## inject-session

29 positives (0 outside the rule's paths), 98 negatives, 1 live comments judged wrong; threshold now 0.75, suggested 0.75.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 29/29 | 100% | 1 | 97% | 8 |
| 0.35 | 29/29 | 100% | 1 | 97% | 8 |
| 0.40 | 29/29 | 100% | 1 | 97% | 8 |
| 0.45 | 29/29 | 100% | 1 | 97% | 8 |
| 0.50 | 29/29 | 100% | 1 | 97% | 7 |
| 0.55 | 29/29 | 100% | 1 | 97% | 6 |
| 0.60 | 29/29 | 100% | 1 | 97% | 6 |
| 0.65 | 29/29 | 100% | 1 | 97% | 6 |
| 0.70 | 29/29 | 100% | 1 | 97% | 6 |
| 0.75 | 29/29 | 100% | 1 | 97% | 6 |
| 0.80 | 26/29 | 100% | 1 | 96% | 5 |
| 0.85 | 17/29 | 100% | 1 | 94% | 2 |
| 0.90 | 10/29 | 100% | 0 | 100% | 1 |
| 0.95 | 1/29 | 100% | 0 | 100% | 1 |

Noise: would comment where the pattern is absent (1):

- https://github.com/langgenius/dify/pull/47419#discussion_r4740581978 (judged wrong live)

Tolerated: pattern present, reviewer let it through (6):

- https://github.com/langgenius/dify/pull/38280/files api/libs/pagination.py `@@ -0,0 +1,86 @@`
- https://github.com/langgenius/dify/pull/41007/files api/controllers/web/wraps.py `@@ -6,11 +6,11 @@`
- https://github.com/langgenius/dify/pull/42248/files api/controllers/common/rbac/locators.py `@@ -6,6 +6,7 @@`
- https://github.com/langgenius/dify/pull/42335/files api/core/memory/token_buffer_memory.py `@@ -64,7 +64,9 @@ def _build_prompt_message_with_files(`
- https://github.com/langgenius/dify/pull/42335/files api/core/ops/ops_trace_manager.py `@@ -1188,7 +1188,7 @@ def dataset_retrieval_trace(self, message_id, timer, **kwargs):`
- https://github.com/langgenius/dify/pull/42335/files api/models/model.py `@@ -1198,12 +1198,7 @@ class Conversation(Base):`

## no-bypass-init

6 positives (0 outside the rule's paths), 357 negatives, 0 live comments judged wrong; threshold now 0.90, suggested 0.90.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 5/6 | 100% | 7 | 42% | 0 |
| 0.35 | 5/6 | 100% | 6 | 45% | 0 |
| 0.40 | 4/6 | 100% | 5 | 44% | 0 |
| 0.45 | 4/6 | 100% | 4 | 50% | 0 |
| 0.50 | 4/6 | 100% | 3 | 57% | 0 |
| 0.55 | 2/6 | 100% | 3 | 40% | 0 |
| 0.60 | 2/6 | 100% | 3 | 40% | 0 |
| 0.65 | 2/6 | 100% | 3 | 40% | 0 |
| 0.70 | 2/6 | 100% | 1 | 67% | 0 |
| 0.75 | 2/6 | 100% | 1 | 67% | 0 |
| 0.80 | 2/6 | 100% | 0 | 100% | 0 |
| 0.85 | 2/6 | 100% | 0 | 100% | 0 |
| 0.90 | 2/6 | 100% | 0 | 100% | 0 |
| 0.95 | 0/6 | - | 0 | - | 0 |

Missed comments (4):

- https://github.com/langgenius/dify/pull/44775#discussion_r4374124655 (jev 0.39)
- https://github.com/langgenius/dify/pull/44837#discussion_r4424553072 (jev 0.51)
- https://github.com/langgenius/dify/pull/46368#discussion_r4587367557 (jev 0.29)
- https://github.com/langgenius/dify/pull/46368#discussion_r4651245459 (jev 0.52)

## no-reflection

14 positives (0 outside the rule's paths), 357 negatives, 0 live comments judged wrong; threshold now 0.90, suggested 0.95.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 14/14 | 100% | 39 | 26% | 24 |
| 0.35 | 14/14 | 100% | 24 | 37% | 23 |
| 0.40 | 14/14 | 100% | 13 | 52% | 21 |
| 0.45 | 14/14 | 100% | 8 | 64% | 19 |
| 0.50 | 14/14 | 100% | 6 | 70% | 19 |
| 0.55 | 14/14 | 100% | 6 | 70% | 19 |
| 0.60 | 14/14 | 100% | 6 | 70% | 19 |
| 0.65 | 14/14 | 100% | 5 | 74% | 19 |
| 0.70 | 14/14 | 100% | 4 | 78% | 18 |
| 0.75 | 13/14 | 100% | 3 | 81% | 14 |
| 0.80 | 13/14 | 100% | 2 | 87% | 11 |
| 0.85 | 13/14 | 100% | 2 | 87% | 10 |
| 0.90 | 12/14 | 100% | 0 | 100% | 8 |
| 0.95 | 12/14 | 100% | 0 | 100% | 6 |

Missed comments (2):

- https://github.com/langgenius/dify/pull/45458#discussion_r4464595002 (jev 0.88)
- https://github.com/langgenius/dify/pull/45458#discussion_r4464598580 (jev 0.74)

Tolerated: pattern present, reviewer let it through (6):

- https://github.com/langgenius/dify/pull/40379/files api/tests/unit_tests/controllers/console/workspace/test_snippets.py `@@ -1,14 +1,17 @@`
- https://github.com/langgenius/dify/pull/42034/files api/fields/base.py `@@ -1,7 +1,27 @@`
- https://github.com/langgenius/dify/pull/45633/files api/tests/unit_tests/commands/test_system.py `@@ -2,6 +2,7 @@`
- https://github.com/langgenius/dify/pull/46416/files api/tests/unit_tests/core/rag/extractor/test_excel_extractor.py `@@ -1,65 +1,45 @@`
- https://github.com/langgenius/dify/pull/46451/files api/tests/unit_tests/controllers/console/workspace/test_endpoint.py `@@ -5,7 +5,7 @@`
- https://github.com/langgenius/dify/pull/47429/files api/core/tools/utils/web_reader_tool.py `@@ -1,11 +1,13 @@`

## no-test-for-type-errors

14 positives (0 outside the rule's paths), 255 negatives, 2 live comments judged wrong; threshold now 0.95, suggested 0.55.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 10/14 | 100% | 2 | 83% | 20 |
| 0.35 | 10/14 | 100% | 2 | 83% | 19 |
| 0.40 | 10/14 | 100% | 2 | 83% | 17 |
| 0.45 | 10/14 | 100% | 2 | 83% | 16 |
| 0.50 | 10/14 | 100% | 1 | 91% | 15 |
| 0.55 | 10/14 | 100% | 1 | 91% | 9 |
| 0.60 | 8/14 | 100% | 1 | 89% | 8 |
| 0.65 | 7/14 | 100% | 1 | 88% | 6 |
| 0.70 | 3/14 | 100% | 1 | 75% | 3 |
| 0.75 | 2/14 | 100% | 1 | 67% | 2 |
| 0.80 | 1/14 | 100% | 1 | 50% | 1 |
| 0.85 | 1/14 | 100% | 1 | 50% | 1 |
| 0.90 | 0/14 | - | 0 | - | 0 |
| 0.95 | 0/14 | - | 0 | - | 0 |

Missed comments (4):

- https://github.com/langgenius/dify/pull/44567#discussion_r4611245164 (hint not matched in scope)
- https://github.com/langgenius/dify/pull/44567#discussion_r4611245247 (hint not matched in scope)
- https://github.com/langgenius/dify/pull/46404#discussion_r4577205798 (hint not matched in scope)
- https://github.com/langgenius/dify/pull/46457#discussion_r4583995474 (hint not matched in scope)

Noise: would comment where the pattern is absent (1):

- https://github.com/langgenius/dify/pull/46463#discussion_r4609485912 (judged wrong live)

Tolerated: pattern present, reviewer let it through (9):

- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-alibabacloud-mysql/tests/unit_tests/test_alibabacloud_mysql_vector.py `@@ -360,8 +360,8 @@ def test_delete_by_ids_table_not_exists(self, mock_pool_class):`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/libs/test_custom_inputs.py `@@ -8,61 +8,61 @@`
- https://github.com/langgenius/dify/pull/45256/files api/tests/unit_tests/core/rag/splitter/test_text_splitter.py `@@ -141,6 +141,7 @@`
- https://github.com/langgenius/dify/pull/45261/files api/tests/unit_tests/core/rag/models/test_document.py `@@ -0,0 +1,226 @@`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/app/app_config/easy_ui_based_app/model_config/test_manager.py `@@ -326,7 +326,7 @@ def test_validate_and_set_defaults_provider_without_slash_converted(`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/app/test_workflow_run.py `@@ -152,8 +152,8 @@ def test_pause_details_response_schema_is_registered() -> None:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/tag/test_tags.py `@@ -1,3 +1,5 @@`
- https://github.com/langgenius/dify/pull/45766/files api/tests/unit_tests/core/plugin/impl/test_model_runtime_factory.py `@@ -405,7 +405,7 @@ def test_create_model_type_instance_builds_model_wrappers(`
- https://github.com/langgenius/dify/pull/46451/files api/tests/unit_tests/controllers/console/workspace/test_endpoint.py `@@ -5,7 +5,7 @@`

## no-type-ignore

21 positives (0 outside the rule's paths), 357 negatives, 1 live comments judged wrong; threshold now 0.75, suggested 0.75.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 21/21 | 100% | 3 | 88% | 18 |
| 0.35 | 21/21 | 100% | 3 | 88% | 18 |
| 0.40 | 21/21 | 100% | 1 | 95% | 18 |
| 0.45 | 21/21 | 100% | 1 | 95% | 18 |
| 0.50 | 21/21 | 100% | 1 | 95% | 18 |
| 0.55 | 21/21 | 100% | 1 | 95% | 18 |
| 0.60 | 21/21 | 100% | 1 | 95% | 18 |
| 0.65 | 21/21 | 100% | 1 | 95% | 18 |
| 0.70 | 21/21 | 100% | 1 | 95% | 17 |
| 0.75 | 21/21 | 100% | 1 | 95% | 17 |
| 0.80 | 20/21 | 100% | 1 | 95% | 16 |
| 0.85 | 14/21 | 100% | 1 | 93% | 14 |
| 0.90 | 9/21 | 100% | 0 | 100% | 8 |
| 0.95 | 3/21 | 100% | 0 | 100% | 0 |

Noise: would comment where the pattern is absent (1):

- https://github.com/langgenius/dify/pull/46648#discussion_r4611517451 (judged wrong live)

Tolerated: pattern present, reviewer let it through (17):

- https://github.com/langgenius/dify/pull/38280/files api/libs/pagination.py `@@ -0,0 +1,86 @@`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-alibabacloud-mysql/tests/unit_tests/test_alibabacloud_mysql_vector.py `@@ -360,8 +360,8 @@ def test_delete_by_ids_table_not_exists(self, mock_pool_class):`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-clickzetta/tests/unit_tests/test_clickzetta_vector.py `@@ -1,19 +1,19 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/controllers/console/app/test_workflow_draft_variable_handlers.py `@@ -0,0 +1,219 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/controllers/console/datasets/rag_pipeline/test_rag_pipeline_draft_variable_handlers.py `@@ -0,0 +1,166 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/libs/test_custom_inputs.py `@@ -8,61 +8,61 @@`
- https://github.com/langgenius/dify/pull/44875/files api/tests/unit_tests/events/test___init__.py `@@ -3,40 +3,42 @@`
- https://github.com/langgenius/dify/pull/44875/files api/tests/unit_tests/events/test_app_event.py `@@ -5,11 +5,12 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_dataset_fields.py `@@ -19,13 +19,15 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_archive_storage.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_external_api.py `@@ -6,7 +6,8 @@`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/app/app_config/easy_ui_based_app/model_config/test_manager.py `@@ -326,7 +326,7 @@ def test_validate_and_set_defaults_provider_without_slash_converted(`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/workflow/nodes/agent_v2/test_session_store.py `@@ -158,7 +158,14 @@ def _install_backend_client(monkeypatch: pytest.MonkeyPatch) -> MagicMock:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/app/test_workflow_run.py `@@ -152,8 +152,8 @@ def test_pause_details_response_schema_is_registered() -> None:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/tag/test_tags.py `@@ -1,3 +1,5 @@`
- https://github.com/langgenius/dify/pull/45320/files api/tests/unit_tests/core/rag/datasource/keyword/jieba/test_jieba_keyword_table_handler.py `@@ -1,140 +1,124 @@`
- https://github.com/langgenius/dify/pull/45766/files api/tests/unit_tests/core/plugin/impl/test_model_runtime_factory.py `@@ -405,7 +405,7 @@ def test_create_model_type_instance_builds_model_wrappers(`

## parse-dont-validate

193 positives (0 outside the rule's paths), 357 negatives, 10 live comments judged wrong; threshold now 0.30, suggested 0.30.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 179/193 | 100% | 7 | 96% | 51 |
| 0.35 | 167/193 | 100% | 5 | 97% | 49 |
| 0.40 | 152/193 | 100% | 4 | 97% | 42 |
| 0.45 | 134/193 | 100% | 4 | 97% | 35 |
| 0.50 | 121/193 | 100% | 4 | 97% | 27 |
| 0.55 | 105/193 | 100% | 3 | 97% | 22 |
| 0.60 | 78/193 | 100% | 3 | 96% | 15 |
| 0.65 | 54/193 | 100% | 2 | 96% | 7 |
| 0.70 | 28/193 | 100% | 0 | 100% | 5 |
| 0.75 | 16/193 | 100% | 0 | 100% | 2 |
| 0.80 | 8/193 | 100% | 0 | 100% | 0 |
| 0.85 | 3/193 | 100% | 0 | 100% | 0 |
| 0.90 | 0/193 | - | 0 | - | 0 |
| 0.95 | 0/193 | - | 0 | - | 0 |

Missed comments (14):

- https://github.com/langgenius/dify/pull/35248#discussion_r3087747017 (hint not matched in scope)
- https://github.com/langgenius/dify/pull/37660#discussion_r3441137059 (jev 0.25)
- https://github.com/langgenius/dify/pull/44567#discussion_r4585320574 (jev 0.16)
- https://github.com/langgenius/dify/pull/45896#discussion_r4597383611 (jev 0.28)
- https://github.com/langgenius/dify/pull/45896#discussion_r4609590062 (jev 0.22)
- https://github.com/langgenius/dify/pull/46353#discussion_r4585162272 (jev 0.25)
- https://github.com/langgenius/dify/pull/46357#discussion_r4627584344 (jev 0.29)
- https://github.com/langgenius/dify/pull/46361#discussion_r4627582040 (jev 0.24)
- https://github.com/langgenius/dify/pull/46361#discussion_r4627582054 (jev 0.27)
- https://github.com/langgenius/dify/pull/46366#discussion_r4680393075 (jev 0.19)
- https://github.com/langgenius/dify/pull/46393#discussion_r4595837125 (jev 0.24)
- https://github.com/langgenius/dify/pull/46461#discussion_r4587380103 (jev 0.28)
- https://github.com/langgenius/dify/pull/46463#discussion_r4609485929 (jev 0.19)
- https://github.com/langgenius/dify/pull/46770#discussion_r4656791456 (hint not matched in scope)

Noise: would comment where the pattern is absent (7):

- https://github.com/langgenius/dify/pull/46351#discussion_r4715939583 (judged wrong live)
- https://github.com/langgenius/dify/pull/46353#discussion_r4913953727 (judged wrong live)
- https://github.com/langgenius/dify/pull/46393#discussion_r4596704487 (judged wrong live)
- https://github.com/langgenius/dify/pull/46461#discussion_r4586849407 (judged wrong live)
- https://github.com/langgenius/dify/pull/46463#discussion_r4595823113 (judged wrong live)
- https://github.com/langgenius/dify/pull/46463#discussion_r4609029706 (judged wrong live)
- https://github.com/langgenius/dify/pull/48271#discussion_r4871242016 (judged wrong live)

Tolerated: pattern present, reviewer let it through (51):

- https://github.com/langgenius/dify/pull/37950/files api/tests/unit_tests/controllers/openapi/test_contract.py `@@ -5,6 +5,7 @@`
- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/controllers/console/workspace/test_members.py `@@ -1,9 +1,14 @@`
- https://github.com/langgenius/dify/pull/40379/files api/tests/unit_tests/fields/test_snippet_fields.py `@@ -1,17 +1,26 @@`
- https://github.com/langgenius/dify/pull/42335/files api/models/model.py `@@ -1198,12 +1198,7 @@ class Conversation(Base):`
- https://github.com/langgenius/dify/pull/42034/files api/fields/workflow_run_fields.py `@@ -6,15 +6,14 @@`
- https://github.com/langgenius/dify/pull/43112/files api/fields/workflow_draft_variable_fields.py `@@ -3,8 +3,9 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/services/test_workflow_draft_variable_service.py `@@ -27,7 +27,7 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-baidu/tests/unit_tests/src/dify_vdb_baidu/test_baidu_vector.py `@@ -1,17 +1,21 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-huawei-cloud/tests/unit_tests/src/dify_vdb_huawei_cloud/test_huawei_cloud_vector.py `@@ -1,7 +1,8 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/services/rag_pipeline/pipeline_template/test_pipeline_template_base.py `@@ -1,15 +1,21 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/core/app/apps/chat/test_generate_response_converter.py `@@ -1,6 +1,8 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/core/app/apps/workflow/test_app_config_manager.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/app/apps/advanced_chat/test_app_config_manager.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/plugin/impl/test_agent.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/services/test_workflow_restore.py `@@ -5,7 +5,7 @@`
- https://github.com/langgenius/dify/pull/44820/files api/tests/unit_tests/core/app/apps/pipeline/test_generate_response_converter.py `@@ -13,7 +13,7 @@`
- https://github.com/langgenius/dify/pull/44822/files api/tests/unit_tests/core/plugin/impl/test_tool.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44822/files api/tests/unit_tests/services/rag_pipeline/pipeline_template/built_in/test_built_in_retrieval.py `@@ -99,7 +99,7 @@ def test_get_builtin_data_reads_from_file_and_caches(mocker: MockerFixture) -> N`
- https://github.com/langgenius/dify/pull/44875/files api/tests/unit_tests/extensions/otel/decorators/handlers/test_generate_handler.py `@@ -6,11 +6,14 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_dataset_fields.py `@@ -19,13 +19,15 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_message_fields.py `@@ -3,7 +3,7 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_workflow_draft_variable_fields.py `@@ -32,7 +32,7 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_archive_storage.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_external_api.py `@@ -6,7 +6,8 @@`
- https://github.com/langgenius/dify/pull/44898/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/src/dify_vdb_analyticdb/test_analyticdb_vector_openapi.py `@@ -1,91 +1,121 @@`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/workflow/nodes/agent_v2/test_session_store.py `@@ -158,7 +158,14 @@ def _install_backend_client(monkeypatch: pytest.MonkeyPatch) -> MagicMock:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/app/test_workflow_run.py `@@ -152,8 +152,8 @@ def test_pause_details_response_schema_is_registered() -> None:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/inner_api/plugin/test_agent_config.py `@@ -2,8 +2,8 @@`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/data_source/test_website_service.py `@@ -463,7 +463,12 @@ def test_get_crawl_status_typed_rejects_invalid_provider(monkeypatch: pytest.Mon`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/model_provider/test_service.py `@@ -1,4 +1,5 @@`
- https://github.com/langgenius/dify/pull/45725/files api/tests/unit_tests/services/enterprise/test_plugin_manager_service.py `@@ -9,13 +9,13 @@`
- https://github.com/langgenius/dify/pull/45729/files api/tests/unit_tests/core/entities/test_provider_configuration.py `@@ -86,7 +86,7 @@ def _build_provider_configuration(*, provider_name: str = "openai") -> ProviderC`
- https://github.com/langgenius/dify/pull/45731/files api/tests/unit_tests/core/app/app_config/common/sensitive_word_avoidance/test_manager.py `@@ -20,14 +20,14 @@ class TestSensitiveWordAvoidanceConfigManagerConvert:`
- https://github.com/langgenius/dify/pull/45726/files api/tests/unit_tests/core/tools/custom_tool/test_tool.py `@@ -10,6 +10,7 @@`
- https://github.com/langgenius/dify/pull/45726/files api/tests/unit_tests/core/tools/mcp_tool/test_provider.py `@@ -43,7 +43,7 @@ def _build_mcp_entity(*, icon: str = "icon.svg") -> MCPProviderEntity:`
- https://github.com/langgenius/dify/pull/45819/files api/tests/unit_tests/core/workflow/test_human_input_adapter.py `@@ -4,10 +4,12 @@`
- https://github.com/langgenius/dify/pull/45875/files api/tests/unit_tests/core/plugin/impl/test_oauth.py `@@ -1,6 +1,6 @@`
- https://github.com/langgenius/dify/pull/45821/files api/tests/unit_tests/core/app/apps/advanced_chat/test_generate_response_converter.py `@@ -1,4 +1,5 @@`
- https://github.com/langgenius/dify/pull/46333/files api/tests/unit_tests/services/test_workflow_collaboration_service.py `@@ -10,18 +10,16 @@`
- https://github.com/langgenius/dify/pull/46357/files api/tests/unit_tests/core/app/app_config/easy_ui_based_app/model_config/test_converter.py `@@ -1,214 +1,418 @@`

## precise-types

100 positives (0 outside the rule's paths), 357 negatives, 11 live comments judged wrong; threshold now 0.30, suggested 0.30.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 76/100 | 93% | 5 | 94% | 35 |
| 0.35 | 73/100 | 95% | 4 | 95% | 30 |
| 0.40 | 69/100 | 94% | 4 | 95% | 28 |
| 0.45 | 58/100 | 95% | 4 | 94% | 25 |
| 0.50 | 54/100 | 96% | 3 | 95% | 20 |
| 0.55 | 52/100 | 96% | 3 | 95% | 17 |
| 0.60 | 48/100 | 96% | 3 | 94% | 16 |
| 0.65 | 43/100 | 95% | 3 | 93% | 9 |
| 0.70 | 34/100 | 97% | 3 | 92% | 8 |
| 0.75 | 31/100 | 100% | 2 | 94% | 8 |
| 0.80 | 28/100 | 100% | 1 | 97% | 7 |
| 0.85 | 20/100 | 100% | 1 | 95% | 4 |
| 0.90 | 14/100 | 100% | 1 | 93% | 3 |
| 0.95 | 9/100 | 100% | 1 | 90% | 2 |

Missed comments (24):

- https://github.com/langgenius/dify/pull/43588#discussion_r4196654446 (hint not matched in scope, labelled concrete-type)
- https://github.com/langgenius/dify/pull/43999#discussion_r4585890856 (jev fine 0.39, labelled concrete-type)
- https://github.com/langgenius/dify/pull/45631#discussion_r4585819413 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45631#discussion_r4586201617 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45631#discussion_r4596263350 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45631#discussion_r4596476398 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45631#discussion_r4609999161 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45631#discussion_r4610337299 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/45970#discussion_r4586202264 (jev explicit-params 0.09, labelled paramspec)
- https://github.com/langgenius/dify/pull/46187#discussion_r4583578947 (jev concrete-type 0.19, labelled paramspec)
- https://github.com/langgenius/dify/pull/46341#discussion_r4585312079 (hint not matched in scope, labelled paramspec)
- https://github.com/langgenius/dify/pull/46365#discussion_r4584163307 (jev fine 0.48, labelled concrete-type)
- https://github.com/langgenius/dify/pull/46387#discussion_r4585567602 (jev concrete-type 0.28, labelled concrete-type)
- https://github.com/langgenius/dify/pull/46393#discussion_r4584155564 (jev explicit-params 0.23, labelled explicit-params)
- https://github.com/langgenius/dify/pull/46438#discussion_r4585302440 (jev fine 0.35, labelled concrete-type)
- https://github.com/langgenius/dify/pull/46442#discussion_r4584139342 (jev concrete-type 0.28, labelled paramspec)
- https://github.com/langgenius/dify/pull/46442#discussion_r4585026182 (jev fine 0.19, labelled paramspec)
- https://github.com/langgenius/dify/pull/46453#discussion_r4584135239 (jev concrete-type 0.12, labelled concrete-type)
- https://github.com/langgenius/dify/pull/46459#discussion_r4583991996 (jev explicit-params 0.23, labelled explicit-params)
- https://github.com/langgenius/dify/pull/46460#discussion_r4746874479 (jev concrete-type 0.21, labelled concrete-type)
- https://github.com/langgenius/dify/pull/46463#discussion_r4583989167 (jev concrete-type 0.29, labelled concrete-type)
- https://github.com/langgenius/dify/pull/47375#discussion_r4720134930 (jev concrete-type 0.29, labelled concrete-type)
- https://github.com/langgenius/dify/pull/47852#discussion_r4815446330 (jev paramspec 0.19, labelled paramspec)
- https://github.com/langgenius/dify/pull/48333#discussion_r4890453851 (hint not matched in scope, labelled paramspec)

Noise: would comment where the pattern is absent (5):

- https://github.com/langgenius/dify/pull/45896#discussion_r4729580844 (judged wrong live)
- https://github.com/langgenius/dify/pull/45970#discussion_r4579152789 (judged wrong live)
- https://github.com/langgenius/dify/pull/46351#discussion_r4584171389 (judged wrong live)
- https://github.com/langgenius/dify/pull/46442#discussion_r4692550815 (judged wrong live)
- https://github.com/langgenius/dify/pull/46644#discussion_r4611043750 (judged wrong live)

Tolerated: pattern present, reviewer let it through (35):

- https://github.com/langgenius/dify/pull/37660/files api/core/app/app_config/common/sensitive_word_avoidance/manager.py `@@ -1,10 +1,73 @@`
- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/controllers/console/workspace/test_members.py `@@ -1,9 +1,14 @@`
- https://github.com/langgenius/dify/pull/42034/files api/fields/base.py `@@ -1,7 +1,27 @@`
- https://github.com/langgenius/dify/pull/42034/files api/fields/workflow_run_fields.py `@@ -6,15 +6,14 @@`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-alibabacloud-mysql/tests/unit_tests/test_alibabacloud_mysql_vector.py `@@ -360,8 +360,8 @@ def test_delete_by_ids_table_not_exists(self, mock_pool_class):`
- https://github.com/langgenius/dify/pull/43112/files api/fields/workflow_draft_variable_fields.py `@@ -3,8 +3,9 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-baidu/tests/unit_tests/src/dify_vdb_baidu/test_baidu_vector.py `@@ -1,17 +1,21 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-chroma/tests/unit_tests/src/dify_vdb_chroma/test_chroma_vector.py `@@ -2,6 +2,7 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/core/app/apps/workflow/test_app_config_manager.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/app/apps/advanced_chat/test_app_config_manager.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/plugin/impl/test_agent.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44822/files api/tests/unit_tests/core/plugin/impl/test_tool.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_dataset_fields.py `@@ -19,13 +19,15 @@`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/fields/test_message_fields.py `@@ -3,7 +3,7 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_external_api.py `@@ -6,7 +6,8 @@`
- https://github.com/langgenius/dify/pull/45142/files api/tests/unit_tests/controllers/console/app/test_workflow.py `@@ -12,7 +12,8 @@`
- https://github.com/langgenius/dify/pull/44898/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/src/dify_vdb_analyticdb/test_analyticdb_vector_openapi.py `@@ -1,91 +1,121 @@`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/agent/test_base_agent_runner.py `@@ -418,10 +418,10 @@ def test_save_agent_thought_serialization_fallbacks(`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/workflow/nodes/agent_v2/test_session_store.py `@@ -158,7 +158,14 @@ def _install_backend_client(monkeypatch: pytest.MonkeyPatch) -> MagicMock:`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/app/test_workflow_run.py `@@ -152,8 +152,8 @@ def test_pause_details_response_schema_is_registered() -> None:`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/model_provider/test_service.py `@@ -1,4 +1,5 @@`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/test_conversation_service.py `@@ -61,7 +61,7 @@ class ConversationServiceTestDataFactory:`
- https://github.com/langgenius/dify/pull/45698/files api/tests/unit_tests/services/knowledge/summaries/test_adapters.py `@@ -196,7 +196,7 @@ def test_generate_uses_document_language(self, sqlite_session: Session, monkeypa`
- https://github.com/langgenius/dify/pull/45725/files api/tests/helpers/unit/services/document_service_validation.py `@@ -106,7 +106,9 @@`
- https://github.com/langgenius/dify/pull/45731/files api/tests/unit_tests/core/agent/test_plugin_entities.py `@@ -59,7 +59,9 @@ class TestAgentStrategyParameterType:`
- https://github.com/langgenius/dify/pull/45726/files api/tests/unit_tests/core/tools/custom_tool/test_tool.py `@@ -10,6 +10,7 @@`
- https://github.com/langgenius/dify/pull/46191/files api/tests/unit_tests/controllers/service_api/app/test_workflow_events.py `@@ -2,11 +2,11 @@`
- https://github.com/langgenius/dify/pull/46188/files api/tests/unit_tests/controllers/web/test_wraps.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/46192/files api/tests/unit_tests/controllers/console/app/test_wraps.py `@@ -1,5 +1,6 @@`
- https://github.com/langgenius/dify/pull/46342/files api/tests/unit_tests/core/memory/test_token_buffer_memory.py `@@ -35,9 +34,8 @@`
- https://github.com/langgenius/dify/pull/46419/files api/tests/unit_tests/core/plugin/impl/test_trigger.py `@@ -2,8 +2,8 @@`
- https://github.com/langgenius/dify/pull/46442/files api/core/tools/utils/message_transformer.py `@@ -56,7 +56,8 @@ def safe_json_value(v):`
- https://github.com/langgenius/dify/pull/46450/files api/tests/unit_tests/core/app/apps/test_message_based_app_generator.py `@@ -13,38 +10,24 @@`
- https://github.com/langgenius/dify/pull/46458/files api/tests/helpers/workflow/mock_nodes.py `@@ -6,8 +6,8 @@`
- https://github.com/langgenius/dify/pull/46453/files api/services/agent/dsl_entities.py `@@ -3,9 +3,9 @@`

## tests-behavior-not-calls

29 positives (0 outside the rule's paths), 255 negatives, 1 live comments judged wrong; threshold now 0.35, suggested 0.35.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 29/29 | 100% | 1 | 97% | 16 |
| 0.35 | 29/29 | 100% | 1 | 97% | 14 |
| 0.40 | 23/29 | 100% | 1 | 96% | 10 |
| 0.45 | 22/29 | 100% | 0 | 100% | 10 |
| 0.50 | 18/29 | 100% | 0 | 100% | 7 |
| 0.55 | 12/29 | 100% | 0 | 100% | 5 |
| 0.60 | 8/29 | 100% | 0 | 100% | 3 |
| 0.65 | 7/29 | 100% | 0 | 100% | 3 |
| 0.70 | 6/29 | 100% | 0 | 100% | 2 |
| 0.75 | 4/29 | 100% | 0 | 100% | 0 |
| 0.80 | 3/29 | 100% | 0 | 100% | 0 |
| 0.85 | 2/29 | 100% | 0 | 100% | 0 |
| 0.90 | 0/29 | - | 0 | - | 0 |
| 0.95 | 0/29 | - | 0 | - | 0 |

Noise: would comment where the pattern is absent (1):

- https://github.com/langgenius/dify/pull/46401#discussion_r4737208569 (judged wrong live)

Tolerated: pattern present, reviewer let it through (14):

- https://github.com/langgenius/dify/pull/37660/files api/tests/unit_tests/core/app/app_config/common/test_sensitive_word_avoidance_manager.py `@@ -1,6 +1,7 @@`
- https://github.com/langgenius/dify/pull/39822/files api/tests/unit_tests/controllers/console/test_wraps.py `@@ -11,6 +11,7 @@`
- https://github.com/langgenius/dify/pull/39822/files api/tests/unit_tests/controllers/console/workspace/test_workspace.py `@@ -1,8 +1,10 @@`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/console/datasets/test_datasets_segments.py `@@ -161,7 +161,7 @@ def test_get_success(self, app: Flask):`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_dataset_service_dataset.py `@@ -174,18 +174,18 @@ def test_get_datasets_filters_by_maintainer_and_rbac_overrides(self):`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_dataset_service_segment.py `@@ -270,9 +270,10 @@ def test_get_child_chunks_applies_keyword_filter_and_paginate(self, account_cont`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_external_dataset_service.py `@@ -143,8 +143,10 @@ def factory():`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/test_analyticdb_vector_openapi.py `@@ -11,6 +10,7 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/models/test_workflow.py `@@ -36,7 +36,7 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/services/test_workflow_draft_variable_service.py `@@ -27,7 +27,7 @@`
- https://github.com/langgenius/dify/pull/45146/files api/tests/unit_tests/services/rag_pipeline/test_rag_pipeline_task_proxy.py `@@ -6,6 +6,7 @@`
- https://github.com/langgenius/dify/pull/45633/files api/tests/unit_tests/commands/test_system.py `@@ -2,6 +2,7 @@`
- https://github.com/langgenius/dify/pull/46401/files api/tests/unit_tests/core/app/apps/completion/test_app_generator.py `@@ -1,23 +1,50 @@`
- https://github.com/langgenius/dify/pull/47448/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/src/dify_vdb_analyticdb/test_analyticdb_vector_sql.py `@@ -1,5 +1,8 @@`

## tests-real-dependencies

180 positives (0 outside the rule's paths), 255 negatives, 11 live comments judged wrong; threshold now 0.35, suggested 0.30.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 162/180 | 66% | 80 | 67% | 48 |
| 0.35 | 157/180 | 66% | 78 | 67% | 44 |
| 0.40 | 146/180 | 69% | 69 | 68% | 43 |
| 0.45 | 135/180 | 70% | 67 | 67% | 37 |
| 0.50 | 121/180 | 73% | 60 | 67% | 34 |
| 0.55 | 107/180 | 74% | 52 | 67% | 33 |
| 0.60 | 91/180 | 74% | 48 | 65% | 31 |
| 0.65 | 76/180 | 75% | 42 | 64% | 28 |
| 0.70 | 63/180 | 76% | 39 | 62% | 28 |
| 0.75 | 59/180 | 80% | 34 | 63% | 26 |
| 0.80 | 45/180 | 80% | 29 | 61% | 22 |
| 0.85 | 32/180 | 88% | 22 | 59% | 15 |
| 0.90 | 23/180 | 96% | 9 | 72% | 10 |
| 0.95 | 10/180 | 100% | 2 | 83% | 3 |

Missed comments (18):

- https://github.com/langgenius/dify/pull/36191#discussion_r3548937501 (hint not matched in scope, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/44888#discussion_r4408644607 (jev inject-dependency 0.22, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/44888#discussion_r4420305690 (jev inject-dependency 0.16, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/44888#discussion_r4420307376 (jev inject-dependency 0.24, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/45696#discussion_r4491633255 (hint not matched in scope, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/45876#discussion_r4511092860 (jev no-double 0.50, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/46184#discussion_r4582418589 (hint not matched in scope, labelled import-real-class)
- https://github.com/langgenius/dify/pull/46333#discussion_r4866925789 (jev no-double 0.31, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/46335#discussion_r4582423964 (jev protocol-di 0.15, labelled import-real-class)
- https://github.com/langgenius/dify/pull/46335#discussion_r4584742794 (jev inject-dependency 0.25, labelled inject-dependency)
- https://github.com/langgenius/dify/pull/46351#discussion_r4578022521 (jev no-double 0.39, labelled inject-dependency)
- https://github.com/langgenius/dify/pull/46416#discussion_r4585027488 (jev import-real-class 0.15, labelled use-sqlite-session)
- https://github.com/langgenius/dify/pull/46416#discussion_r4851134909 (jev inject-dependency 0.26, labelled import-real-class)
- https://github.com/langgenius/dify/pull/46422#discussion_r4577088037 (jev no-double 0.44, labelled import-real-class)
- https://github.com/langgenius/dify/pull/46460#discussion_r4586853392 (jev protocol-di 0.26, labelled inject-dependency)
- https://github.com/langgenius/dify/pull/46460#discussion_r4736740238 (jev inject-dependency 0.25, labelled import-real-class)
- https://github.com/langgenius/dify/pull/46460#discussion_r4746874461 (jev inject-dependency 0.22, labelled import-real-class)
- https://github.com/langgenius/dify/pull/48271#discussion_r4871584165 (jev import-real-class 0.21, labelled import-real-class)

Noise: would comment where the pattern is absent (80):

- https://github.com/langgenius/dify/pull/37950/files api/tests/unit_tests/controllers/openapi/test_app_run_streaming.py `@@ -3,13 +3,36 @@`
- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/services/test_trigger_provider_service.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/tasks/test_delete_account_task.py `@@ -6,9 +6,12 @@`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/console/datasets/test_datasets_document.py `@@ -207,7 +207,7 @@ def test_get_with_fetch_true_counts_segments(self, app: Flask, patch_tenant, pat`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/console/datasets/test_datasets_segments.py `@@ -161,7 +161,7 @@ def test_get_success(self, app: Flask):`
- https://github.com/langgenius/dify/pull/42034/files api/tests/unit_tests/controllers/console/snippets/test_snippet_workflow.py `@@ -641,7 +641,9 @@ def delete_active_workflow(**_kwargs):`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-clickzetta/tests/unit_tests/test_clickzetta_vector.py `@@ -1,19 +1,19 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/controllers/console/datasets/rag_pipeline/test_rag_pipeline_draft_variable.py `@@ -178,7 +178,7 @@ def test_delete_variables_success(self, app: Flask, sqlite_db, editor_user):`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-chroma/tests/unit_tests/src/dify_vdb_chroma/test_chroma_vector.py `@@ -2,6 +2,7 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-huawei-cloud/tests/unit_tests/src/dify_vdb_huawei_cloud/test_huawei_cloud_vector.py `@@ -1,7 +1,8 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-upstash/tests/unit_tests/src/dify_vdb_upstash/test_upstash_vector.py `@@ -1,7 +1,9 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/core/app/features/hosting_moderation/test_hosting_moderation.py `@@ -1,19 +1,24 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/core/external_data_tool/test_factory.py `@@ -4,7 +4,7 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/core/plugin/impl/test_exc.py `@@ -7,13 +7,13 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/core/app/apps/common/test_graph_runtime_state_support.py `@@ -1,8 +1,10 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/core/app/apps/pipeline/test_pipeline_queue_manager.py `@@ -17,19 +17,22 @@`
- https://github.com/langgenius/dify/pull/44816/files api/tests/unit_tests/services/enterprise/test_base.py `@@ -4,6 +4,7 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/plugin/impl/test_agent.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/services/tools/test_tools_manage_service.py `@@ -6,7 +6,9 @@`
- https://github.com/langgenius/dify/pull/44820/files api/tests/unit_tests/core/telemetry/test___init__.py `@@ -3,7 +3,8 @@`
- https://github.com/langgenius/dify/pull/44822/files api/tests/unit_tests/core/plugin/impl/test_tool.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/44822/files api/tests/unit_tests/services/rag_pipeline/pipeline_template/built_in/test_built_in_retrieval.py `@@ -99,7 +99,7 @@ def test_get_builtin_data_reads_from_file_and_caches(mocker: MockerFixture) -> N`
- https://github.com/langgenius/dify/pull/44881/files api/tests/unit_tests/factories/file_factory/test_builders.py `@@ -1,13 +1,12 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_archive_storage.py `@@ -1,10 +1,13 @@`
- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_external_api.py `@@ -6,7 +6,8 @@`
- https://github.com/langgenius/dify/pull/44888/files api/tests/unit_tests/services/test_api_token_service.py `@@ -9,7 +9,7 @@`
- https://github.com/langgenius/dify/pull/45168/files api/tests/unit_tests/controllers/web/test_human_input_form.py `@@ -57,11 +57,10 @@ def database_session(`
- https://github.com/langgenius/dify/pull/45180/files api/tests/unit_tests/controllers/service_api/conftest.py `@@ -6,9 +6,12 @@`
- https://github.com/langgenius/dify/pull/45336/files api/tests/unit_tests/core/agent/test_base_agent_runner.py `@@ -418,10 +418,10 @@ def test_save_agent_thought_serialization_fallbacks(`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/console/tag/test_tags.py `@@ -1,3 +1,5 @@`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/inner_api/plugin/test_agent_config.py `@@ -2,8 +2,8 @@`
- https://github.com/langgenius/dify/pull/45458/files api/tests/unit_tests/controllers/service_api/app/test_app.py `@@ -12,7 +12,7 @@`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/core/tools/test_tool_label_manager.py `@@ -27,7 +27,7 @@ class _DatabaseBinding:`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/data_source/test_website_service.py `@@ -463,7 +463,12 @@ def test_get_crawl_status_typed_rejects_invalid_provider(monkeypatch: pytest.Mon`
- https://github.com/langgenius/dify/pull/45698/files api/tests/unit_tests/tasks/test_clean_dataset_task.py `@@ -77,26 +72,8 @@ def pipeline_id() -> str:`
- https://github.com/langgenius/dify/pull/45633/files api/tests/unit_tests/commands/test_system.py `@@ -2,6 +2,7 @@`
- https://github.com/langgenius/dify/pull/45725/files api/tests/helpers/unit/services/document_service_validation.py `@@ -106,7 +106,9 @@`
- https://github.com/langgenius/dify/pull/45725/files api/tests/unit_tests/services/enterprise/test_account_deletion_sync.py `@@ -6,7 +6,8 @@`
- https://github.com/langgenius/dify/pull/45725/files api/tests/unit_tests/services/enterprise/test_plugin_manager_service.py `@@ -9,13 +9,13 @@`
- https://github.com/langgenius/dify/pull/45729/files api/tests/unit_tests/core/callback_handler/test_index_tool_callback_handler.py `@@ -1,12 +1,12 @@`

Tolerated: pattern present, reviewer let it through (48):

- https://github.com/langgenius/dify/pull/37639/files api/tests/unit_tests/services/test_knowledge_retrieval_inner_service.py `@@ -74,14 +74,14 @@ def _build_source() -> Source:`
- https://github.com/langgenius/dify/pull/39822/files api/tests/unit_tests/controllers/console/test_wraps.py `@@ -11,6 +11,7 @@`
- https://github.com/langgenius/dify/pull/39822/files api/tests/unit_tests/controllers/console/workspace/test_workspace.py `@@ -1,8 +1,10 @@`
- https://github.com/langgenius/dify/pull/39822/files api/tests/unit_tests/libs/test_login.py `@@ -266,10 +266,10 @@ def test_returns_account_and_tenant_id(self, mocker: MockerFixture):`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/console/app/test_conversation_api.py `@@ -30,7 +30,7 @@ def test_completion_conversation_list_returns_paginated_result(app: Flask, monke`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/console/workspace/test_workspace.py `@@ -291,7 +291,7 @@ def test_get_success(self, app: Flask):`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/controllers/service_api/dataset/test_document.py `@@ -851,9 +851,10 @@ def test_delete_document_dataset_not_found(self, mock_db, mock_doc_svc, app: Fla`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_annotation_service.py `@@ -395,10 +395,11 @@ def test_get_annotation_list_by_app_id_should_return_items_with_keyword(self) ->`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_dataset_service_dataset.py `@@ -174,18 +174,18 @@ def test_get_datasets_filters_by_maintainer_and_rbac_overrides(self):`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_dataset_service_segment.py `@@ -270,9 +270,10 @@ def test_get_child_chunks_applies_keyword_filter_and_paginate(self, account_cont`
- https://github.com/langgenius/dify/pull/38280/files api/tests/unit_tests/services/test_external_dataset_service.py `@@ -143,8 +143,10 @@ def factory():`
- https://github.com/langgenius/dify/pull/40379/files api/tests/unit_tests/controllers/console/workspace/test_snippets.py `@@ -1,14 +1,17 @@`
- https://github.com/langgenius/dify/pull/41007/files api/tests/unit_tests/controllers/web/test_wraps.py `@@ -1,6 +1,10 @@`
- https://github.com/langgenius/dify/pull/42034/files api/tests/unit_tests/controllers/console/app/test_workflow_run_api.py `@@ -153,13 +153,12 @@ def test_workflow_run_list_returns_frontend_history_contract(`
- https://github.com/langgenius/dify/pull/44458/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/test_analyticdb_vector_openapi.py `@@ -11,6 +10,7 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/controllers/console/app/test_workflow_draft_variable_handlers.py `@@ -0,0 +1,219 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/controllers/console/datasets/rag_pipeline/test_rag_pipeline_draft_variable_handlers.py `@@ -0,0 +1,166 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/models/test_workflow.py `@@ -36,7 +36,7 @@`
- https://github.com/langgenius/dify/pull/43112/files api/tests/unit_tests/services/test_workflow_draft_variable_service.py `@@ -27,7 +27,7 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-baidu/tests/unit_tests/src/dify_vdb_baidu/test_baidu_vector.py `@@ -1,17 +1,21 @@`
- https://github.com/langgenius/dify/pull/44775/files api/providers/vdb/vdb-tidb-on-qdrant/tests/unit_tests/src/dify_vdb_tidb_on_qdrant/test_tidb_on_qdrant_vector.py `@@ -1,5 +1,4 @@`
- https://github.com/langgenius/dify/pull/44815/files api/tests/unit_tests/core/plugin/impl/test_asset.py `@@ -6,7 +6,7 @@`
- https://github.com/langgenius/dify/pull/44817/files api/tests/unit_tests/core/app/apps/test_message_generator.py `@@ -1,21 +1,39 @@`
- https://github.com/langgenius/dify/pull/44837/files api/tests/unit_tests/core/agent/test_cot_chat_agent_runner.py `@@ -42,17 +42,24 @@ def is_final(self):`
- https://github.com/langgenius/dify/pull/45142/files api/tests/unit_tests/controllers/console/app/test_workflow.py `@@ -12,7 +12,8 @@`
- https://github.com/langgenius/dify/pull/44898/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/src/dify_vdb_analyticdb/test_analyticdb_vector.py `@@ -1,18 +1,75 @@`
- https://github.com/langgenius/dify/pull/44898/files api/providers/vdb/vdb-analyticdb/tests/unit_tests/src/dify_vdb_analyticdb/test_analyticdb_vector_openapi.py `@@ -1,91 +1,121 @@`
- https://github.com/langgenius/dify/pull/45146/files api/tests/unit_tests/services/rag_pipeline/test_rag_pipeline_task_proxy.py `@@ -6,6 +6,7 @@`
- https://github.com/langgenius/dify/pull/45168/files api/tests/unit_tests/core/test_provider_manager.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/45472/files api/tests/unit_tests/services/model_provider/test_service.py `@@ -1,4 +1,5 @@`
- https://github.com/langgenius/dify/pull/45633/files api/tests/unit_tests/commands/test_retention.py `@@ -165,7 +164,7 @@ class TestArchiveWorkflowRunsCases:`
- https://github.com/langgenius/dify/pull/45729/files api/tests/unit_tests/core/entities/test_provider_configuration.py `@@ -86,7 +86,7 @@ def _build_provider_configuration(*, provider_name: str = "openai") -> ProviderC`
- https://github.com/langgenius/dify/pull/45726/files api/tests/unit_tests/core/tools/test_tool_file_manager.py `@@ -12,25 +12,23 @@`
- https://github.com/langgenius/dify/pull/45968/files api/tests/unit_tests/core/prompt/test_advanced_prompt_transform.py `@@ -1,8 +1,8 @@`
- https://github.com/langgenius/dify/pull/46188/files api/tests/unit_tests/controllers/web/test_wraps.py `@@ -1,3 +1,4 @@`
- https://github.com/langgenius/dify/pull/46342/files api/tests/unit_tests/core/memory/test_token_buffer_memory.py `@@ -35,9 +34,8 @@`
- https://github.com/langgenius/dify/pull/46335/files api/tests/unit_tests/services/test_clear_free_plan_tenant_expired_logs.py `@@ -1,23 +1,27 @@`
- https://github.com/langgenius/dify/pull/46357/files api/tests/unit_tests/core/app/app_config/easy_ui_based_app/model_config/test_converter.py `@@ -1,214 +1,418 @@`
- https://github.com/langgenius/dify/pull/46387/files api/tests/unit_tests/core/rag/datasource/vdb/test_vector_factory.py `@@ -1,48 +1,50 @@`
- https://github.com/langgenius/dify/pull/46401/files api/tests/unit_tests/core/app/apps/completion/test_app_generator.py `@@ -1,23 +1,50 @@`

## types-in-origin-code

4 positives (0 outside the rule's paths), 255 negatives, 0 live comments judged wrong; threshold now 0.50, suggested 0.50.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 4/4 | 100% | 0 | 100% | 4 |
| 0.35 | 4/4 | 100% | 0 | 100% | 4 |
| 0.40 | 4/4 | 100% | 0 | 100% | 4 |
| 0.45 | 4/4 | 100% | 0 | 100% | 3 |
| 0.50 | 4/4 | 100% | 0 | 100% | 3 |
| 0.55 | 3/4 | 100% | 0 | 100% | 3 |
| 0.60 | 3/4 | 100% | 0 | 100% | 2 |
| 0.65 | 3/4 | 100% | 0 | 100% | 2 |
| 0.70 | 3/4 | 100% | 0 | 100% | 2 |
| 0.75 | 3/4 | 100% | 0 | 100% | 2 |
| 0.80 | 2/4 | 100% | 0 | 100% | 1 |
| 0.85 | 0/4 | - | 0 | - | 0 |
| 0.90 | 0/4 | - | 0 | - | 0 |
| 0.95 | 0/4 | - | 0 | - | 0 |

Tolerated: pattern present, reviewer let it through (3):

- https://github.com/langgenius/dify/pull/44885/files api/tests/unit_tests/libs/test_schedule_utils.py `@@ -1,6 +1,7 @@`
- https://github.com/langgenius/dify/pull/46451/files api/tests/helpers/unit/libs/_human_input/support.py `@@ -2,7 +2,9 @@`
- https://github.com/langgenius/dify/pull/46459/files api/tests/e2e_tests/contracts/libs/_human_input/test_form_service.py `@@ -3,10 +3,13 @@`

## unrelated-change

7 positives (0 outside the rule's paths), 373 negatives, 0 live comments judged wrong; threshold now 0.90, suggested 0.90.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 4/7 | 100% | 27 | 13% | 0 |
| 0.35 | 4/7 | 100% | 22 | 15% | 0 |
| 0.40 | 4/7 | 100% | 19 | 17% | 0 |
| 0.45 | 4/7 | 100% | 19 | 17% | 0 |
| 0.50 | 4/7 | 100% | 15 | 21% | 0 |
| 0.55 | 4/7 | 100% | 14 | 22% | 0 |
| 0.60 | 4/7 | 100% | 13 | 24% | 0 |
| 0.65 | 4/7 | 100% | 13 | 24% | 0 |
| 0.70 | 4/7 | 100% | 12 | 25% | 0 |
| 0.75 | 4/7 | 100% | 10 | 29% | 0 |
| 0.80 | 4/7 | 100% | 7 | 36% | 0 |
| 0.85 | 4/7 | 100% | 3 | 57% | 0 |
| 0.90 | 4/7 | 100% | 0 | 100% | 0 |
| 0.95 | 2/7 | 100% | 0 | 100% | 0 |

Missed comments (3):

- https://github.com/langgenius/dify/pull/35804#discussion_r3193231742 (jev 0.02)
- https://github.com/langgenius/dify/pull/38280#discussion_r3510172787 (jev 0.05)
- https://github.com/langgenius/dify/pull/43112#discussion_r4536639533 (jev 0.06)

## use-inspect-unwrap

5 positives (0 outside the rule's paths), 357 negatives, 0 live comments judged wrong; threshold now 0.50, suggested 0.50.

| threshold | hits | fix | noise | precision | tolerated |
|---|---|---|---|---|---|
| 0.30 | 4/5 | 100% | 0 | 100% | 2 |
| 0.35 | 4/5 | 100% | 0 | 100% | 2 |
| 0.40 | 4/5 | 100% | 0 | 100% | 2 |
| 0.45 | 4/5 | 100% | 0 | 100% | 2 |
| 0.50 | 4/5 | 100% | 0 | 100% | 2 |
| 0.55 | 3/5 | 100% | 0 | 100% | 1 |
| 0.60 | 3/5 | 100% | 0 | 100% | 1 |
| 0.65 | 3/5 | 100% | 0 | 100% | 0 |
| 0.70 | 2/5 | 100% | 0 | 100% | 0 |
| 0.75 | 2/5 | 100% | 0 | 100% | 0 |
| 0.80 | 2/5 | 100% | 0 | 100% | 0 |
| 0.85 | 0/5 | - | 0 | - | 0 |
| 0.90 | 0/5 | - | 0 | - | 0 |
| 0.95 | 0/5 | - | 0 | - | 0 |

Missed comments (1):

- https://github.com/langgenius/dify/pull/46362#discussion_r4582179686 (jev 0.28)

Tolerated: pattern present, reviewer let it through (2):

- https://github.com/langgenius/dify/pull/36791/files api/tests/test_containers_integration_tests/controllers/console/workspace/test_members.py `@@ -1,9 +1,14 @@`
- https://github.com/langgenius/dify/pull/46419/files api/tests/unit_tests/controllers/console/app/test_model_config.py `@@ -3,6 +3,7 @@`
