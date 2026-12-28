# Komuta MCP

Komuta MCP sayesinde, Komuta üzerindeki işlerinizi artık panele girmeden, doğrudan yapay zeka asistanınıza söyleyerek halledebilirsiniz. Proje açmak, bir uygulamayı yayınlamak, veritabanı kurmak, servis loglarına bakmak veya faturaları görüntülemek gibi işler tek bir mesajla yapılabilir hale gelir. Aşağıda asistanın sizin için yapabileceği her şey, kategori kategori listelenmiştir.

Kurulum için: [https://www.komuta.io/docs/mcp/mcp-setup](https://www.komuta.io/docs/mcp/mcp-setup)

---

## Kaç Araç Var?

Komuta MCP **331 araç** sunar; hepsi aşağıda kategori kategori listelenmiştir.

Bu kadar aracın hepsi aynı anda kullanılmaz. Asistan önce isteğinizin hangi işe ait olduğunu belirler (`komuta_select_workflow`) ve yalnızca o işin araçlarıyla ilerler.

## 0.3.0 Sürümünde Neler Değişti?

- **Ödeme ve satın alma konsolda tamamlanır.** Asistan artık ekstreyi cüzdan bakiyesinden ödemez, Always on eklentisini satın almaz ve Doktor AI'ı açmaz. Fiyatı ve koşulları gösterir, işlemi sizin tamamlayacağınız konsol sayfasını verir. `komuta_get_balance_payment_page`, `komuta_get_keep_awake_purchase_page` ve `komuta_get_doctor_ai_subscription_page`; `komuta_pay_statement_from_balance`, `komuta_purchase_service_keep_awake` ve `komuta_start_service_doctor_ai_subscription` araçlarının yerini aldı.
- **Gateway test istekleri ikiye ayrıldı.** `komuta_send_gateway_read_request` GET, HEAD ve OPTIONS isteği gönderir. `komuta_send_gateway_test_request` artık yalnız POST, PUT, PATCH ve DELETE isteği gönderir; bu istekler backend'inizdeki veriyi gerçekten değiştirir.
- **Çalışma klasörüne varsayılan servis kaydı yok.** `komuta_get_local_service_context` ve `komuta_set_local_service_context` artık `https://mcp.komuta.io/mcp` adresinde sunulmuyor.

Asistanınız hâlâ eski araç adlarını gösteriyorsa yeni bir sohbet başlatın: bir sohbet, başladığı andaki araç listesiyle devam eder.

---

## Workflow & Onboarding Tools (4)

| Tool | Açıklama |
|---|---|
| `komuta_select_workflow` | İsteğin hangi işe ait olduğunu belirler; diğer tüm araçlardan önce çağrılır. |
| `komuta_end_workflow` | İş bittiğinde veya bırakıldığında aktif iş akışını kapatır. |
| `komuta_get_started` | Komuta MCP bağlantısı ve ilk adımlar için rehber getirir. |
| `komuta_list_organizations` | Hesabın üye olduğu organizasyonları ve bağlı olunanı listeler. |

## Project Tools (4)

| Tool | Açıklama |
|---|---|
| `komuta_list_regions` | PaaS bölgelerini listeler. |
| `komuta_list_projects` | Kullanıcının projelerini listeler. |
| `komuta_create_project` | Yeni proje oluşturur. |
| `komuta_check_repo_connected` | Bir repo'nun zaten bir projeye bağlı olup olmadığını kontrol eder. |

## Stack Tools (15)

Yeni servisler Stack ile yayınlanır: repo kökündeki `komuta.yaml` doğrulanır, bir plan çıkarılır ve onayınızla uygulanır. Ayrıntılar: [Stack](stacks.md).

| Tool | Açıklama |
|---|---|
| `komuta_verify_stack_manifest_file` | Yerel `komuta.yaml` dosyasının doğrulamaya hazır olduğunu kontrol eder. |
| `komuta_get_stack_publish_context` | Yayın için gereken hesap, hedef, bağlantı ve fiyat seçeneklerini getirir. |
| `komuta_resolve_repo_source` | Bir repo URL'ini hangi Git bağlantısının gördüğünü ve kullanılacak branch'i bulur. |
| `komuta_set_stack_profile` | Tercih edilen Stack yazım stilini kaydeder. |
| `komuta_list_stacks` | Mevcut Stack'leri listeler. |
| `komuta_validate_stack` | `komuta.yaml` dosyasını doğrular. |
| `komuta_plan_stack` | 30 dakika geçerli, değişmez bir Stack planı oluşturur. |
| `komuta_get_stack_plan` | Oluşturulmuş bir planı yeniden okur. |
| `komuta_create_stack_secret_handoff` | Eksik gizli değerlerin girilmesi için tek kullanımlık, 15 dakikalık konsol linki üretir. |
| `komuta_apply_stack` | Geçerli bir planı uygular. |
| `komuta_get_stack_run` | Bir Stack çalışmasının durumunu getirir. |
| `komuta_resume_stack_run` | Kısmen başarısız bir çalışmanın yalnızca başarısız adımlarını yeniden dener. |
| `komuta_get_stack_drift` | Canlı kaynakların Stack'in son uyguladığı hâlle eşleşip eşleşmediğini raporlar. |
| `komuta_export_stack` | Aktif Stack'i `komuta.yaml` olarak dışa aktarır. |
| `komuta_delete_stack` | Stack kaydını siler; Stack'in oluşturduğu servisler, addon'lar ve alan adları çalışmaya devam eder. |

## Service Tools (19)

| Tool | Açıklama |
|---|---|
| `komuta_discover_repo_services` | Bir repo branch'indeki deploy edilebilir servisleri keşfeder. |
| `komuta_list_services` | Servisleri listeler. |
| `komuta_get_service_overview` | Servisin durum kartını (status overview) getirir. |
| `komuta_get_service_details` | Servis yapılandırmasını getirir. |
| `komuta_get_service_health_probes` | Servisin sağlık kontrollerini getirir. |
| `komuta_get_service_routing` | Servisin yönlendirme ayarlarını getirir. |
| `komuta_list_service_dependencies` | Servisin bağımlılıklarını listeler. |
| `komuta_list_service_ports` | Servisin portlarını listeler. |
| `komuta_get_service_deploy_options` | Servis için varsayılan deploy ayarlarını getirir. |
| `komuta_get_service_pipeline_status` | Servisin son/belirli deploy'unun pipeline durumunu getirir. |
| `komuta_get_pipeline_task_logs` | Bir pipeline adımının ham loglarını getirir. |
| `komuta_trigger_pipeline` | Servisi yeniden deploy eder (redeploy). |
| `komuta_change_branch` | Servisin bağlı olduğu branch'i değiştirir. |
| `komuta_preview_service_source_change` | Servisi yeni bir repo adresine taşımanın ne yapacağını hiçbir şeyi değiştirmeden gösterir. |
| `komuta_change_service_source` | Bir repodan build edilen servisleri, branch ve ayarlarını koruyarak reponun yeni adresine taşır. |
| `komuta_set_service_replicas` | HPA kapalıyken replica sayısını değiştirir. |
| `komuta_start_service_maintenance` | Servisi bakım moduna alır; ziyaretçiler bakım sayfası görür. |
| `komuta_end_service_maintenance` | Bakım modunu kapatır ve servisi yeniden başlatır. |
| `komuta_delete_service` | Servisi, job'ı veya cron job'ı kalıcı olarak siler; kullandığı addon'lar korunur. |

## Rollout Tools (10)

| Tool | Açıklama |
|---|---|
| `komuta_list_service_rollouts` | Servisin rollout'larını listeler. |
| `komuta_get_service_rollout_status` | Rollout durumunu getirir. |
| `komuta_get_service_rollout_history` | Rollout geçmişini getirir. |
| `komuta_pause_service_rollout` | Rollout'u duraklatır. |
| `komuta_resume_service_rollout` | Duraklatılmış rollout'u devam ettirir. |
| `komuta_promote_service_rollout` | Rollout'u canlıya alır. |
| `komuta_abort_service_rollout` | Rollout'u iptal eder. |
| `komuta_retry_service_rollout` | Rollout'u yeniden dener. |
| `komuta_rollback_service_rollout` | Önceki sürüme geri döner. |
| `komuta_restart_service_rollout` | Rollout'u yeniden başlatır. |

## Sleep & Always On Tools (9)

| Tool | Açıklama |
|---|---|
| `komuta_get_service_sleep_state` | Servisin çalışıyor mu uyuyor mu olduğunu ve nedenini getirir. |
| `komuta_get_service_sleep_history` | Uyku, uyanma ve Always on olaylarını listeler. |
| `komuta_hibernate_service` | Servisi uyutur. |
| `komuta_wake_service` | Servisi uyandırır. |
| `komuta_set_service_auto_sleep` | Otomatik uykuyu açar veya kapatır. |
| `komuta_get_free_hours_usage` | Organizasyonun bu ayki ücretsiz saat kullanımını getirir. |
| `komuta_get_service_keep_awake` | Servisin Always on eklentisinin durumunu getirir. |
| `komuta_get_keep_awake_purchase_page` | Always on eklentisinin fiyatını ve koşullarını gösterir, satın alacağınız konsol sayfasını verir. |
| `komuta_cancel_service_keep_awake` | Always on eklentisini kapatır. |

## Service Doctor Tools (9)

| Tool | Açıklama |
|---|---|
| `komuta_assess_service` | Service Doctor ile servisi değerlendirir ve öneriler üretir. |
| `komuta_get_service_doctor_report` | Servisin güncel Service Doctor raporunu getirir: karar, bulgular, riskler ve kapsam boşlukları. |
| `komuta_get_service_deploy_check` | Konsoldaki deploy penceresinde görünen, deploy öncesi Service Doctor kontrolünü getirir. |
| `komuta_verify_service_doctor_finding` | Kendi yaptığınız bir değişikliğin bulguyu giderip gidermediğini kontrol eder. |
| `komuta_get_service_fleet_comparison` | Servisin son 7 gününü benzer servislerin anonim rakamlarıyla karşılaştırır. |
| `komuta_get_project_service_doctor_overview` | Bir projedeki tüm servislerin sağlığını getirir. |
| `komuta_get_service_doctor_portfolio` | Hesabın bağlı olduğu tüm organizasyonların sağlığını getirir. |
| `komuta_get_service_doctor_badge` | Servisin README rozetinin açık olup olmadığını ve markdown'ını getirir. |
| `komuta_change_service_doctor_badge` | README rozetini açar, bağlantısını yeniler veya kapatır. |

## Service Doctor Recommendation Tools (7)

| Tool | Açıklama |
|---|---|
| `komuta_accept_critical_recommendation` | Bir öneriyi kabul eder. |
| `komuta_defer_critical_recommendation` | Bir öneriyi seçilen tarihe kadar erteler. |
| `komuta_dismiss_critical_recommendation` | Bir öneriyi reddeder. |
| `komuta_prepare_recommendation_action_plan` | Kabul edilen öneri için uygulama planı hazırlar. |
| `komuta_approve_recommendation_action_plan` | Hazırlanan planı onaylar. |
| `komuta_record_recommendation_applied` | Elle uygulanan planı tamamlandı olarak kaydeder. |
| `komuta_verify_recommendation_action` | Uygulanan önerinin sonucunu yeniden değerlendirerek doğrular. |

## One-Click Fix Tools (4)

| Tool | Açıklama |
|---|---|
| `komuta_list_service_doctor_fixes` | Komuta'nın kendisinin düzeltebileceği bulguları ve uygulanmış düzeltmeleri listeler. |
| `komuta_preview_service_doctor_fix` | Bir bulguyu düzeltmek için Komuta'nın neyi değiştireceğini hiçbir şeyi değiştirmeden gösterir. |
| `komuta_apply_service_doctor_fix` | Önizlenen düzeltmeyi uygular ve deploy başlatır. |
| `komuta_verify_service_doctor_fix` | Uygulanan düzeltmenin işe yarayıp yaramadığını kontrol eder. |

## Service Doctor Report Tools (8)

| Tool | Açıklama |
|---|---|
| `komuta_list_service_doctor_report_schedules` | Organizasyonun zamanlanmış sağlık raporlarını listeler. |
| `komuta_create_service_doctor_report_schedule` | E-postayla veya kanallara gönderilen zamanlanmış bir sağlık raporu oluşturur. |
| `komuta_update_service_doctor_report_schedule` | Zamanlanmış raporu değiştirir; örneğin duraklatır veya saatlerini değiştirir. |
| `komuta_delete_service_doctor_report_schedule` | Zamanlanmış raporu siler. |
| `komuta_send_service_doctor_report_now` | Zamanlanmış raporu hemen gönderir; sonraki gönderim kaymaz. |
| `komuta_preview_service_doctor_report_schedule` | Raporun önizlemesini göndermeden gösterir. |
| `komuta_get_service_doctor_pilot_requests` | Organizasyonun beyaz etiketli raporları veya uyum kanıt paketini denemek için başvurup başvuramayacağını gösterir. |
| `komuta_request_service_doctor_pilot` | Bu özelliklerden biri için Komuta'dan pilot ister. |

## Doktor AI Tools (6)

| Tool | Açıklama |
|---|---|
| `komuta_explain_service_doctor_findings` | Servisin güncel bulgularının olası kök nedenini açıklar. |
| `komuta_draft_service_doctor_remediation` | Bir bulguyu büyük olasılıkla giderecek yapılandırma değişikliklerini taslak olarak hazırlar. |
| `komuta_draft_service_doctor_postmortem` | Seçilen zaman aralığı için postmortem taslağı hazırlar. |
| `komuta_get_service_doctor_ai_subscription` | Organizasyonun Doktor AI aboneliğini, deneme süresini ve fiyatını getirir. |
| `komuta_get_doctor_ai_subscription_page` | Doktor AI'ın fiyatını ve ücretsiz deneme süresini gösterir, bir organizasyon yöneticisinin açacağı konsol sayfasını verir. |
| `komuta_cancel_service_doctor_ai_subscription` | Organizasyonun Doktor AI eklentisini iptal eder. |

## Dockerfile Tools (3)

| Tool | Açıklama |
|---|---|
| `komuta_generate_dockerfile` | Dockerfile üretimi için prompt + platform build kurallarını getirir (Dockerfile yazmadan/düzenlemeden ÖNCE zorunlu). |
| `komuta_validate_dockerfile` | Dockerfile'ı platform kurallarına karşı doğrular (yazdıktan/düzenledikten SONRA zorunlu). |
| `komuta_validate_dockerfile_location` | Dockerfile'ın, seçilen servisin kendi dizininde olduğunu doğrular (monorepo senaryoları için zorunlu). |

## Environment Variable Tools (4)

| Tool | Açıklama |
|---|---|
| `komuta_list_service_env_vars` | Servisin ortam değişkenlerini listeler. |
| `komuta_set_service_env_vars` | Bir veya birden çok ortam değişkenini tek seferde ekler/günceller. |
| `komuta_copy_service_secrets` | Gizli değerleri, değerleri göstermeden başka bir servisten kopyalar. |
| `komuta_apply_service_env_vars` | Kaydedilen ortam değişkenlerini çalışan servise uygular. |

## Environment Group Tools (7)

| Tool | Açıklama |
|---|---|
| `komuta_list_env_groups` | Ortam gruplarını listeler. |
| `komuta_get_env_group` | Bir grubun değişkenlerini ve hangi servislerde kullanıldığını getirir. |
| `komuta_create_env_group` | Yeni, boş bir ortam grubu oluşturur. |
| `komuta_set_env_group_variables` | Gruptaki değişkenleri ekler/günceller. |
| `komuta_preview_env_group_import` | Bir grubu servise aktarmadan önce farkları gösterir. |
| `komuta_import_env_group` | Grubun seçilen değişkenlerini servise aktarır. |
| `komuta_push_env_group` | Grubun güncel değerlerini seçilen servislere gönderir. |

## Autodeploy Tools (2)

| Tool | Açıklama |
|---|---|
| `komuta_get_service_auto_deploy` | Servisin auto-deploy konfigürasyonunu getirir. |
| `komuta_set_service_auto_deploy` | Servisin auto-deploy konfigürasyonunu uygular. |

## Scaling Tools (2)

| Tool | Açıklama |
|---|---|
| `komuta_get_service_hpa` | Servisin otomatik ölçeklendirme (HPA) ayarlarını getirir. |
| `komuta_set_service_hpa` | Servisin otomatik ölçeklendirme (HPA) ayarlarını uygular. |

## Domain Tools (5)

| Tool | Açıklama |
|---|---|
| `komuta_list_domains` | Servislere bağlı özel domain'leri ve DNS/TLS durumlarını listeler. |
| `komuta_list_attachable_services` | Domain bağlanabilecek servisleri listeler. |
| `komuta_create_domain` | Bir servise özel domain bağlar. |
| `komuta_refresh_domain_validation` | DNS ve sertifika doğrulamasını yeniden çalıştırır. |
| `komuta_delete_domain` | Domain bağlantısını kalıcı olarak kaldırır. |

## Storage Tools (6)

| Tool | Açıklama |
|---|---|
| `komuta_list_storage_attachments` | Servise bağlı kalıcı depolama alanlarını listeler. |
| `komuta_list_storage_packages` | Depolama planlarını listeler. |
| `komuta_list_service_directories` | Bağlama yolu seçmek için servisin dizinlerini listeler. |
| `komuta_create_storage_attachment` | Servise yeni depolama alanı ekler. |
| `komuta_update_storage_attachment` | Depolama alanının planını veya ayarlarını değiştirir. |
| `komuta_delete_storage_attachment` | Depolama alanını ve içindeki veriyi kalıcı olarak siler. |

## Access Protection Tools (18)

| Tool | Açıklama |
|---|---|
| `komuta_get_service_access_policy` | Servise kimlerin erişebildiğini gösterir. |
| `komuta_preview_service_access_change` | Bir erişim değişikliğinin etkisini uygulamadan gösterir. |
| `komuta_apply_service_access_change` | Onaylanan erişim değişikliğini uygular. |
| `komuta_explain_service_access` | Bir ziyaretçinin bir sayfayı açıp açamayacağını ve hangi kuralın karar verdiğini açıklar. |
| `komuta_list_service_access_shares` | Korumalı servise giriş yapabilenleri listeler. |
| `komuta_list_service_access_share_candidates` | Servisin paylaşılabileceği üyeleri ve organizasyonları listeler. |
| `komuta_save_service_access_share` | Bir paylaşım ekler veya günceller. |
| `komuta_delete_service_access_share` | Bir paylaşımı kaldırır. |
| `komuta_list_service_access_tokens` | Makineler için servis token'larını listeler. |
| `komuta_create_service_access_token` | Yeni servis token'ı oluşturur. |
| `komuta_delete_service_access_token` | Bir servis token'ını siler. |
| `komuta_get_service_access_mesh_peers` | Özel ağ üzerinden doğrudan erişebilen servisleri gösterir. |
| `komuta_set_service_access_mesh_peers` | Özel ağ üzerinden doğrudan erişebilen servisleri belirler. |
| `komuta_list_service_access_events` | Giriş, erişim ve ret olaylarını listeler. |
| `komuta_get_organization_access_sharing` | Organizasyon dışına paylaşım ayarını gösterir. |
| `komuta_set_organization_access_sharing` | Organizasyon dışına paylaşımı açar veya kapatır. |
| `komuta_list_organization_access_identity_providers` | Organizasyonun kimlik sağlayıcılarını listeler. |
| `komuta_get_access_identity_keys` | Uygulamanın ziyaretçi kimliğini doğrulamak için kullanacağı anahtarları getirir. |

## Static Outbound IP Tools (3)

| Tool | Açıklama |
|---|---|
| `komuta_get_static_egress` | Organizasyonun sabit çıkış IP'sinin ya da tek bir servisin durumunu getirir: çıkış, adres, aylık ücret, ilk ve ikinci sunucunuzun bağlantısı ile ajan sürümü ve kullanım. Servis için: anahtarı, sabit adresten hangi çağrıların çıktığı, veritabanı ve diğer TCP hedefleri ve çıktığı sunucu. |
| `komuta_set_static_egress` | Organizasyonun çıkışını değiştirir: Komuta adresine ya da kendi sunucuya geçer, çıkışı kapatır, adresi bırakır, ilk ya da ikinci sunucu için kurulum komutu oluşturur ya da birinin bağlantısını keser. Onayınızla çalışır; ücret doğuran adımda önce ücreti gösterir. |
| `komuta_set_service_static_egress` | Bir servisi değiştirir: anahtarını açar ya da kapatır, sabit adresten hangi çağrıların çıkacağını seçer, veritabanı ve diğer TCP hedeflerini belirler, çıkacağı sunucuyu seçer, proxy parolasını yeniler ya da eskisini bitirir. Adımın servisi yeniden dağıtıp dağıtmayacağını önce söyler; onayınızla çalışır. |

Ayrıntılar: [Sabit Çıkış IP'si](static-outbound-ip.md).

## Job Tools (8)

| Tool | Açıklama |
|---|---|
| `komuta_get_job_configuration` | Job yapılandırmasını getirir. |
| `komuta_get_cronjob_state` | CronJob durumunu getirir. |
| `komuta_get_active_job_runs` | Devam eden çalışmaları getirir. |
| `komuta_list_job_runs` | Çalışma geçmişini listeler. |
| `komuta_run_job_now` | Job'ı hemen bir kez çalıştırır. |
| `komuta_cancel_job_run` | Devam eden bir çalışmayı iptal eder. |
| `komuta_suspend_cronjob` | Zamanlanmış çalışmaları durdurur. |
| `komuta_resume_cronjob` | Zamanlanmış çalışmaları yeniden başlatır. |

## Addon Tools (8)

| Tool | Açıklama |
|---|---|
| `komuta_create_database` | Yönetilen Postgres instance'ı oluşturur. |
| `komuta_create_documentdb` | MongoDB uyumlu, yönetilen DocumentDB instance'ı oluşturur. |
| `komuta_create_rabbitmq` | Yönetilen RabbitMQ instance'ı oluşturur. |
| `komuta_create_valkey` | Yönetilen Valkey instance'ı oluşturur. |
| `komuta_list_addons` | Yönetilen addon'ları listeler. |
| `komuta_get_addon` | Addon durumunu getirir (status poll). |
| `komuta_get_addon_connection_info` | Addon bağlantı bilgilerini getirir. |
| `komuta_list_addon_plans` | Yönetilen addon planlarını listeler. |

## Addon Lifecycle Tools (49)

Postgres, DocumentDB, Valkey ve RabbitMQ için aynı işlemler ayrı araçlarla yapılır.

| Tool | Açıklama |
|---|---|
| `komuta_restart_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Instance'ı yeniden başlatır. |
| `komuta_backup_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Yedek almayı başlatır. |
| `komuta_schedule_deletion_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Instance'ın silinmesini zamanlar. |
| `komuta_cancel_deletion_postgres` / `_documentdb` / `_valkey` / `_rabbitmq` | Zamanlanmış silmeyi iptal eder. |
| `komuta_preview_postgres_plan_change` / `documentdb` / `valkey` / `rabbitmq` | Plan değişikliğini uygulamadan gösterir. |
| `komuta_change_postgres_plan` / `documentdb` / `valkey` / `rabbitmq` | Onaylanan plana geçer. |
| `komuta_get_postgres_restore_points` / `documentdb` | Kullanılabilir geri yükleme noktalarını listeler. |
| `komuta_restore_latest_postgres` / `_documentdb` | Son yedekten geri yükler. |
| `komuta_cancel_postgres_restore` / `documentdb` | Devam eden geri yüklemeyi iptal eder. |
| `komuta_rotate_postgres_credentials` / `documentdb` | Instance'a yeni kimlik bilgileri verir; eskilerini kullanan istemcilerin bağlantısı kesilir. |
| `komuta_get_postgres_backup_health` / `documentdb` | Yedekleme sağlığını getirir. |
| `komuta_soft_suspend_postgres` | Postgres'in genel adresini ve özel ağ paylaşımını durdurur; veritabanı çalışmaya devam eder. |
| `komuta_hard_suspend_postgres` | Postgres'i tamamen durdurur; diski ve yedekleri korunur. |
| `komuta_resume_postgres` | Askıya alınan Postgres'i devam ettirir. |
| `komuta_list_postgres_databases` | Bir Postgres instance'ının veritabanlarını boyutları ve bağlantı paylarıyla listeler. |
| `komuta_copy_postgres_database` | Bu ya da başka bir Postgres instance'ındaki bir veritabanını yeni bir veritabanına kopyalar; istenirse kopyadaki kişisel verileri maskeler ve seçilen hesapları gerçek bırakır. |
| `komuta_scan_postgres_personal_data` | Bir Postgres veritabanında kişisel veri tutan sütunları örnekten bulur; hiçbir değeri göstermez. |
| `komuta_preview_postgres_kept_accounts` | Maskeli bir kopyanın gerçek bırakacağı hesap ve kayıtları, kopyanın sınırlarına karşı sayar; hiçbir değeri göstermez. |
| `komuta_import_postgres_from_server` | Komuta dışındaki bir PostgreSQL sunucusundan veritabanı içe aktarır; kaynağın parolası sohbetten geçer. |
| `komuta_list_postgres_imports` | Bir Postgres instance'ına yapılan kopyalamaları ve içe aktarmaları listeler. |
| `komuta_get_postgres_import` | Bir kopyalamanın ya da içe aktarmanın ilerlemesini ve kontrol raporunu gösterir. |
| `komuta_confirm_postgres_import` | Kontrolü bitmiş ve onay bekleyen bir kopyalamayı ya da içe aktarmayı yükler. |
| `komuta_cancel_postgres_import` | Bitmemiş bir kopyalamayı ya da içe aktarmayı durdurur. |
| `komuta_retry_postgres_import` | Başarısız bir kopyalamayı ya da içe aktarmayı yeniden başlatır. |
| `komuta_refresh_addon_backup_status` | Addon yedek durumunu yeniler. |
| `komuta_list_addon_alerts` | Addon alarm kurallarını listeler. |

## Connection Tools (6)

| Tool | Açıklama |
|---|---|
| `komuta_list_git_connections` | Git servis bağlantılarını listeler. |
| `komuta_list_registry_connections` | Container registry bağlantılarını listeler. |
| `komuta_get_github_install_url` | GitHub App kurulum URL'ini getirir. |
| `komuta_list_connection_repos` | Bir Git bağlantısı üzerinden görünen repoları listeler. |
| `komuta_list_connection_branches` | Bir repo'nun branch'lerini bağlantı üzerinden listeler. |
| `komuta_create_registry_connection` | Yeni container registry bağlantısı oluşturur. |

## API Gateway Tools (12)

| Tool | Açıklama |
|---|---|
| `komuta_list_api_gateways` | API Gateway'leri listeler. |
| `komuta_get_api_gateway` | Gateway detaylarını getirir. |
| `komuta_get_api_gateway_pricing` | Gateway fiyatlandırmasını getirir. |
| `komuta_create_api_gateway` | Oluşturulduğu andan itibaren ücretlendirilen, yönetilen bir API Gateway oluşturur. |
| `komuta_update_gateway_settings` | Gateway genelindeki ayarları değiştirir. |
| `komuta_get_gateway_version` | Gateway sürümünü getirir. |
| `komuta_upgrade_gateway_version` | Gateway'i platformun güncel sürümüne taşır; geri dönüşü yoktur. |
| `komuta_get_gateway_scale` | Replica ayarlarını getirir. |
| `komuta_set_gateway_scale` | Replica ayarlarını değiştirir. |
| `komuta_get_gateway_bandwidth` | Bant genişliği planlarını ve kullanımı getirir. |
| `komuta_set_gateway_bandwidth_plan` | Bant genişliği planını değiştirir. |
| `komuta_delete_api_gateway` | Gateway'i siler. |

## Gateway API & Endpoint Tools (15)

| Tool | Açıklama |
|---|---|
| `komuta_list_gateway_apis` | Gateway'deki API'leri listeler. |
| `komuta_list_gateway_api_candidates` | Gateway'e eklenebilecek servisleri listeler. |
| `komuta_attach_gateway_api` | Bir servisi gateway'e genel bir yol altında bağlar. |
| `komuta_update_gateway_api` | Bir API'nin ayarlarını değiştirir. |
| `komuta_detach_gateway_api` | API'yi ve endpoint'lerini gateway'den kaldırır; servis silinmez. |
| `komuta_clear_gateway_api_cache` | Bir API'nin önbellekteki tüm yanıtlarını temizler. |
| `komuta_list_gateway_operations` | Gateway endpoint'lerini listeler. |
| `komuta_create_gateway_operation` | Bir yol ve yöntem kümesine kendi politikalarını verir. |
| `komuta_update_gateway_operation` | Bir endpoint'in ayarlarını değiştirir. |
| `komuta_delete_gateway_operation` | Endpoint'in kendi politikalarını kaldırır; yol, API'sinin politikalarıyla yanıt vermeye devam eder. |
| `komuta_clear_gateway_operation_cache` | Bir endpoint'in önbellekteki tüm yanıtlarını temizler. |
| `komuta_preview_gateway_openapi_import` | OpenAPI içe aktarmanın hangi endpoint'leri ekleyeceğini hiçbir şey kaydetmeden gösterir. |
| `komuta_import_gateway_openapi` | Bir OpenAPI tanımındaki endpoint'leri API'ye ekler. |
| `komuta_get_gateway_api_definition` | API'ye en son içe aktarılan OpenAPI tanımını getirir. |
| `komuta_get_gateway_api_reference` | Gateway'in API'yi çağıranlar için ürettiği referansı getirir. |

## Gateway Caller & Quota Tools (12)

| Tool | Açıklama |
|---|---|
| `komuta_list_gateway_keys` | Gateway anahtarlarını listeler. |
| `komuta_create_gateway_key` | Yeni bir çağıran anahtarı üretir; anahtar yalnız bir kez gösterilir. |
| `komuta_update_gateway_key` | Çağıranın etiketini, limitlerini, izinli API'lerini veya bitiş tarihini değiştirir. |
| `komuta_rotate_gateway_key` | Çağıranın anahtarını, ayarlarını koruyarak yeniler. |
| `komuta_revoke_gateway_key` | Seçilen anahtarı iptal eder. |
| `komuta_list_gateway_usage_plans` | Kullanım planlarını listeler. |
| `komuta_create_gateway_usage_plan` | Çağıranlar için adlandırılmış bir limit ve izinli API kümesi oluşturur. |
| `komuta_update_gateway_usage_plan` | Kullanım planını değiştirir; plandaki tüm çağıranlar değişikliği alır. |
| `komuta_delete_gateway_usage_plan` | Kullanım planını siler. |
| `komuta_get_gateway_usage` | Her çağıranın istek sayılarını ve kota kullanımını getirir. |
| `komuta_set_gateway_quota_store` | Kotaların sayıldığı Valkey instance'ını seçer. |
| `komuta_refresh_gateway_quota_store` | Kota deposunun parolası değiştiğinde yeni parolayı yeniden okur. |

## Gateway Configuration Tools (13)

| Tool | Açıklama |
|---|---|
| `komuta_preview_gateway_config` | Kaydedilmiş yapılandırmayı önizler. |
| `komuta_get_gateway_pending_changes` | Bekleyen değişiklikleri getirir. |
| `komuta_apply_gateway_config` | Önizlenen yapılandırmayı uygular. |
| `komuta_get_gateway_live_config` | Canlı yapılandırmayı getirir. |
| `komuta_list_gateway_revisions` | Kaydedilmiş yapılandırma değişikliklerini en yeniden başlayarak listeler. |
| `komuta_get_gateway_revision_diff` | Bir revizyonun neyi değiştirdiğini alan alan gösterir. |
| `komuta_restore_gateway_revision` | Yapılandırmayı bir revizyondaki hâline geri döndürür. |
| `komuta_export_gateway_configuration` | Gateway'in API'lerini, endpoint'lerini, ayarlarını ve kullanım planlarını dışa aktarır; çağıran anahtarları asla dahil edilmez. |
| `komuta_preview_gateway_configuration_import` | Bir yapılandırmayı içe aktarmanın neyi değiştireceğini hiçbir şey kaydetmeden gösterir. |
| `komuta_import_gateway_configuration` | Bir yapılandırmayı gateway'e kopyalar; çağıran anahtarları asla kopyalanmaz. |
| `komuta_list_gateway_secrets` | Gateway'in gizli değerlerini adlarıyla listeler; değerler asla gösterilmez. |
| `komuta_set_gateway_secret` | Başlık kurallarının backend'e gönderdiği bir gizli değeri oluşturur veya değiştirir. |
| `komuta_delete_gateway_secret` | Gateway'in bir gizli değerini siler. |

## Gateway Test & Monitoring Tools (7)

| Tool | Açıklama |
|---|---|
| `komuta_get_gateway_test_targets` | Test isteklerinin gönderilebileceği yerleri getirir. |
| `komuta_send_gateway_read_request` | Gateway üzerinden GET, HEAD veya OPTIONS test isteği gönderir. |
| `komuta_send_gateway_test_request` | Gateway üzerinden POST, PUT, PATCH veya DELETE test isteği gönderir; backend'deki veriyi gerçekten değiştirir. |
| `komuta_get_gateway_test_trail` | Gateway'in bir test isteğini nasıl işlediğini gösterir. |
| `komuta_get_gateway_metrics` | İstek metriklerini getirir. |
| `komuta_get_gateway_bandwidth_metrics` | Zaman içindeki giden trafiği getirir. |
| `komuta_get_gateway_jwt_check` | Token yayıncısını ve son token retlerini kontrol eder. |

## Alert Tools (14)

| Tool | Açıklama |
|---|---|
| `komuta_list_alert_rules` | Alarm kurallarını listeler. |
| `komuta_get_alert_rule` | Bir alarm kuralını getirir. |
| `komuta_list_alert_templates` | Alarm şablonlarını listeler. |
| `komuta_create_alert_rule` | Yeni alarm kuralı oluşturur. |
| `komuta_update_alert_rule` | Alarm kuralını günceller. |
| `komuta_delete_alert_rule` | Alarm kuralını siler. |
| `komuta_deploy_alert_rule` | Alarm kuralını devreye alır. |
| `komuta_undeploy_alert_rule` | Alarm kuralını devreden çıkarır. |
| `komuta_set_alert_enabled` | Alarm kuralını açar veya kapatır. |
| `komuta_get_alert_history` | Alarm geçmişini getirir. |
| `komuta_list_notification_channels` | Bildirim kanallarını listeler. |
| `komuta_create_notification_channel` | E-posta bildirim kanalı oluşturur; Slack, Teams ve webhook kanalları konsolda oluşturulur. |
| `komuta_set_notification_channel_active` | Bildirim kanalını açar veya kapatır. |
| `komuta_test_notification_channel` | Bir kanal üzerinden test bildirimi gönderir. |

## Observability & Audit Tools (4)

| Tool | Açıklama |
|---|---|
| `komuta_query_service_logs` | Servisin pod loglarını sorgular. |
| `komuta_query_service_traces` | Servisin trace'lerini arar. |
| `komuta_get_trace_detail` | Bir trace'in detayını getirir. |
| `komuta_query_security_audit` | Güvenlik denetim olaylarını getirir. |

## Billing & Pricing Tools (12)

| Tool | Açıklama |
|---|---|
| `komuta_get_service_invoices` | Servisin güncel dönem ücretlerini ve fatura geçmişini getirir. |
| `komuta_get_account_cost` | Hesabın güncel dönem maliyetini getirir. |
| `komuta_get_account_cost_history` | Hesabın maliyet geçmişini getirir. |
| `komuta_get_build_minutes_usage` | Build dakikası hakkını ve kullanımını getirir. |
| `komuta_get_account_billing_status` | Hesabın faturalandırma durumunu getirir. |
| `komuta_get_account_wallet` | Cüzdan bakiyesini getirir. |
| `komuta_list_wallet_transactions` | Cüzdan hareketlerini listeler. |
| `komuta_list_account_statements` | Hesap ekstrelerini listeler. |
| `komuta_get_statement_items` | Ekstre kalemlerini getirir. |
| `komuta_get_statement_payment_link` | Seçilen ekstre için ödeme linki üretir. |
| `komuta_get_balance_payment_page` | Ekstreyi ve cüzdan bakiyesini gösterir, bakiyeden ödeyeceğiniz konsol sayfasını verir. |
| `komuta_list_resource_packages` | PaaS kaynak paketlerini listeler (paket seçimi her zaman kullanıcıya aittir, ajan seçmez). |

## Sandbox Tools (26)

Sandbox, asistanın uygulamanızı Komuta üzerinde yazıp çalıştırdığı uzak bir kodlama çalışma alanıdır; siz de canlı önizlemeden takip edersiniz. İşlemci ve depolama saatlik ücretlendirilir; çalışma alanı uyurken depolama ücretlendirilmeye devam eder.

| Tool | Açıklama |
|---|---|
| `komuta_list_sandbox_projects` | Sandbox çalışma alanı açabileceğiniz projeleri listeler. |
| `komuta_get_sandbox_catalog` | Yeni bir çalışma alanının başlayabileceği repoları ve teknolojileri listeler. |
| `komuta_quote_sandbox` | Bir repodan açılacak yeni çalışma alanı için kesin, süreli bir fiyat alır. |
| `komuta_start_sandbox_from_idea` | Repo yerine Komuta şablonundan başlayan bir çalışma alanı hazırlar. |
| `komuta_quote_sandbox_from_idea` | Şablondan başlayan yeni çalışma alanı için kesin, süreli bir fiyat alır. |
| `komuta_open_sandbox` | Onaylanan fiyatın çalışma alanını açar; ücretlendirme başlar. |
| `komuta_get_sandbox_opening` | Bir çalışma alanı açılışını ve fiyatını getirir. |
| `komuta_continue_sandbox_project` | Bir projedeki sandbox çalışmasının nerede kaldığını, yeni bir sohbette devam etmek için gösterir. |
| `komuta_get_sandbox` | Çalışma alanının durumunu ve önizleme adresini getirir. |
| `komuta_resume_sandbox` | Uyuyan çalışma alanını uyandırır; ücretlendirme yeniden başlar. |
| `komuta_list_sandbox_files` | Çalışma alanındaki bir dizini listeler. |
| `komuta_search_sandbox_files` | Çalışma alanının kaynak dosyalarında metin arar. |
| `komuta_read_sandbox_file` | Çalışma alanındaki bir dosyayı okur. |
| `komuta_write_sandbox_file` | Bir dosya oluşturur veya içeriğini değiştirir. |
| `komuta_patch_sandbox_file` | Bir dosyanın bir kısmını düzenler. |
| `komuta_run_sandbox_command` | Bilgisayarınızda değil, çalışma alanında bir komut çalıştırır. |
| `komuta_get_sandbox_command` | Bir komutun durumunu ve çıktısını getirir. |
| `komuta_stop_sandbox_command` | Çalışan bir komutu durdurur. |
| `komuta_restart_sandbox_development` | Çalışma alanının geliştirme sunucusunu yeniden başlatır. |
| `komuta_view_sandbox_screenshot` | Çalışma alanının oluşturduğu bir sayfanın ekran görüntüsünü gösterir. |
| `komuta_search_sandbox_images` | Uygulama için lisanslı stok fotoğraf arar. |
| `komuta_save_sandbox` | Fikirden başlayan bir çalışma alanını GitHub reponuza kaydeder. |
| `komuta_update_sandbox_from_github` | GitHub'da yapılan değişiklikleri çalışma alanına getirir. |
| `komuta_finish_sandbox_update` | Çakışma bekleyen bir GitHub güncellemesini tamamlar veya bırakır. |
| `komuta_get_sandbox_publication` | Çalışma alanının Komuta'da canlı olup olmadığını ve adresini getirir. |
| `komuta_prepare_sandbox_publication` | Çalışma alanını canlıya hazırlar ve aylık fiyatı getirir; onayı ve canlıya alma işini tarayıcıda siz yaparsınız. |
