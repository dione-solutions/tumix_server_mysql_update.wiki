# Mysql version update reports by files

Here you can find more details about the mysql version update for each file from the project

This report follows the same file structure from the original project (tumix_server). So you can find more info from the desired file by just searching it by its name.

## Main Pages:

It follows some `summary` files containing the main updates made separated by each system:

### Updates on `tumix_server`:
  - [Tumix Server updates](./Tumix_Server_Updates)

### Automated tests on `tumix_server`:
  - [Tumix Server automated tests](./Tumix_Automated_Tests)

### Updates on `tumix_front`:
  - [Tumix Front updates](./Tumix_Front_Updates)

### Updates on `transport-pf-server`:
  - [Tumix STOS Server updates](./Tumix_STOS_Server_Updates)

### Updates on `tumix_server/common-develop` (STOS dependency):
  - [Tumix Server common develop updates](./Tumix_Server_Common_Develop_Updates)

## Files containing queries with **impacted behavior**

It follows below a list of the files with queries that were impacted by the version update.
These updates were made after an actual strange behavior was identified when running the application.

1 - On `tumix_server`:

The list below include the files that **were actually updated** due to errors found when running the application:
- [supplier utils](supplier.util.ts)
- [auth controller](authenticate.controller.ts)
- [analysis-trade/list](analysis-trade-list.controller.ts)
- [driver-file/list](driver-file-list.controller.ts)
- [driver-trouble/list](driver-trouble.controller.ts)
- [external-file-upload](external-file-upload.controller.ts)
- [cargo-negotiation-list/list](cargo-negotiation-list.controller.ts)
- [cargo-follow-offer-list/list](cargo-follow-offer-list.controller.ts)
- [truck-negotiation-list/list](truck-negotiation-list.controller.ts)
- [truck-follow-offer-list/list](truck-follow-offer-list.controller.ts)

Besides the files above, we also found erros on the files below on the automated tests. These however **didn't require an update** up until now:

- [bill-output.util](bill-output.util.ts)
- [cargo-pattern-management.util](cargo-pattern-management.util.ts)

2 - On `tumix_server/common-develop`:

The files below **required update**:
- [auth controller](authenticate.controller.ts)

3 - On `tumix_front`:

The files below **required update**:
- src/app/utils/jp-date-adapter.ts

4 - On `transport-pf-server`:

The files below **required update**:
- src/utils/front/pf-truck-number.util.ts
- src/utils/front/pf-transport-request.util.ts
- src/utils/front/pf-transport-received.util.ts

## Files that didn't require an update

All the files that were not listed above, didn't require a specific update even though there might be some update recommendations. Since the application didn't throw any explicit error, they were not modified:


- [sequelize-hook](sequelize-hook.ts)
- [sequelize.ts](sequelize.ts)

- [common-hr](common-hr-auto-set-data.ts)

- [admin-service](admin-service-claim.controller.ts)
- [data-interface](data-interface.mysql.controller.ts)
- [driver-achieve](driver-achieve.controller.ts)
- [driver-auth](driver-auth.controller.ts)
- [driver-fieldshared](driver-fieldshared.controller.ts)
- [driver-message](driver-message.controller.ts)
- [driver-news](driver-news.controller.ts)
- [driver-operation](driver-operation.controller.ts)
- [driver-photo](driver-photo.controller.ts)
- [driver-place](driver-place.controller.ts)
- [driver-profile](driver-profile.controller.ts)
- [driver-push](driver-push.controller.ts)
- [driver-read](driver-read.controller.ts)
- [driver-record](driver-record.controller.ts)
- [driver-schedule](driver-schedule.controller.ts)
- [driver-trouble](driver-trouble.controller.ts)
- [driver-truck](driver-truck.controller.ts)

- [generality.controller](generality.controller.ts)
- [notification.controller](notification.controller.ts)
- [personal-data](personal-data.controller.ts)

- [ta-applied](ta-applied-details.controller.ts)
- [ta-desktopnotice](ta-desktopnotice-management-controller.ts)
- [ta-notice](ta-notice-management-controller.ts)
- [test-data](test-data.controller.ts)


- [hr-working](hr-working-data.controller.ts)


- [agreement.controller](agreement.controller.ts)
- [alternate-user](alternate-user.controller.ts)
- [attendance.controller](attendance.controller.ts)
- [bill-output](bill-output.controller.ts)
- [cargo-dispatch](cargo-dispatch-deck-add-driver.controller.ts)
- [cargo-no](cargo-no-cargo.ts)
- [cargo-pattern](cargo-pattern-controller.ts)
- [cargo-sell](cargo-sell-buy-list.controller.ts)
- [cargo-using](cargo-using-token.ts)
- [claim.controller](claim.controller.ts)
- [compliance-info](compliance-info-type.controller.ts)
- [custom-filter](custom-filter.controller.ts)

- [digitacho-management](digitacho-management.controller.ts)
- [dispatch-cargo](dispatch-cargo-search-balloon.controller.ts)
- [dispatch-chip](dispatch-chip.controller.ts)
- [dispatch-daily](dispatch-daily-list.controller.ts)
- [dispatch-deck](dispatch-deck.controller.ts)
- [dispatch-timeline](dispatch-timeline.controller.ts)
- [dispatch-weekly](dispatch-weekly-list.controller.ts)
- [driver-deck](driver-deck.controller.ts)
- [driver-management](driver-management.controller.ts)
- [file-download](file-download.controller.ts)
- [file-upload](file-upload.controller.ts)
- [hr-alert](hr-alert-2024revision.controller.ts)
- [hr-alert](hr-alert.controller.ts)
- [hr-alert](hr-alert-list.controller.ts)
- [hr-allowance](hr-allowance.controller.ts)
- [hr-allowance](hr-allowance-edit.controller.ts)
- [hr-allowance](hr-allowance-set.controller.ts)
- [hr-analysis](hr-analysis.controller.ts)
- [hr-attendance](hr-attendance.controller.ts)
- [hr-attendance](hr-attendance-output.controller.ts)
- [hr-chart](hr-chart.controller.ts)
- [hr-commission](hr-commission.controller.ts)
- [hr-custom](hr-custom-attendance-column.controller.ts)
- [hr-daily](hr-daily-report.controller.ts)
- [hr-daily](hr-daily-work.controller.ts)
- [hr-external](hr-external-custom-column.controller.ts)
- [hr-external](hr-external-file-delete.controller.ts)
- [hr-external](hr-external-output-pattern.controller.ts)
- [hr-fuel](hr-fuel.controller.ts)
- [hr-highway](hr-highway.controller.ts)
- [hr-improvement](hr-improvement-grid.controller.ts)
- [hr-improvement](hr-improvement-standards.controller.ts)
- [hr-labor](hr-labor-regulations.controller.ts)
- [hr-labor](hr-labor-regulations-edit.controller.ts)
- [hr-mail](hr-mail-destination.controller.ts)
- [hr-mail](hr-mail-group.controller.ts)
- [hr-modification](hr-modification-analysis.controller.ts)
- [hr-monthly](hr-monthly-report.controller.ts)
- [hr-move](hr-move-detail-data.controller.ts)
- [hr-operation](hr-operation.controller.ts)
- [hr-output](hr-output.controller.ts)
- [hr-over](hr-over-time-list.controller.ts)
- [hr-personal](hr-personal-2024revision.controller.ts)
- [hr-personal](hr-personal.controller.ts)
- [hr-place](hr-place.controller.ts)
- [hr-rest](hr-rest.controller.ts)
- [hr-rollcall](hr-rollcall-resetting.controller.ts)
- [hr-salary](hr-salary-allowance.controller.ts)
- [hr-shared](hr-shared-select-driver.controller.ts)
- [hr-summary](hr-summary.controller.ts)
- [hr-tariff](hr-tariff.controller.ts)
- [hr-tariff](hr-tariff-info.controller.ts)
- [hr-variable](hr-variable-work.controller.ts)
- [hr-variable](hr-variable-work-schedule.controller.ts)
- [hr-variable](hr-variable-work-term-setting.controller.ts)
- [master-data](master-data.contorller.ts)
- [monthly-evaluation](monthly-evaluation-2024revision.controller.ts)
- [monthly-evaluation](monthly-evaluation.controller.ts)
- [navigation-history](navigation-history.controller.ts)
- [negotiation-badge](negotiation-badge.controller.ts)
- [operation-order](operation-order-output.controller.ts)
- [operations-schedule](operations-schedule.controller.ts)
- [paid-holiday](paid-holiday.controller.ts)
- [payment.controller](payment.controller.ts)
- [productivity.controller](productivity.controller.ts)
- [receipt-sending](receipt-sending-item.controller.ts)
- [request-group](request-group.controller.ts)
- [review.controller](review.controller.ts)
- [service-claim](service-claim.controller.ts)
- [shipping-order](shipping-order.controller.ts)
- [standby-loading](standby-loading.controller.ts)
- [supplier.controller2](supplier.controller2.ts)
- [supplier.controller](supplier.controller.ts)
- [ta-apply](ta-apply.ts)
- [tc-cargo](tc-cargo-edit.controller.ts)
- [tc-cargo](tc-cargo-negotiation.controller.ts)
- [tc-cargo](tc-cargo-pattern-edit.controller.ts)
- [tc-cargo](tc-cargo-qka.controller.ts)
- [tc-cargo](tc-cargo-regist.controller.ts)
- [tc-cargo](tc-cargo-register-file-import.controller.ts)
- [tc-carrier](tc-carrier-flame.contorller.ts)
- [tc-company](tc-company-info-management-it-tenko.controller.ts)
- [tc-driver](tc-driver-file.controller.ts)
- [tc-driver](tc-driver-movement-info.controller.ts)
- [tc-driver](tc-driver-notice.controller.ts)
- [tc-history](tc-history.controller.ts)
- [tc-notice](tc-notice-carrier-info.controller.ts)
- [tc-number](tc-number-information.controller.ts)
- [tc-one](tc-one-time-password.controller.ts)
- [tc-supplier](tc-supplier-register-file-import.controller.ts)
- [tc-team](tc-team-management.ts)
- [truck-detail](truck-detail.controller.ts)
- [truck-detail](truck-detail-edit.controller.ts)
- [truck-management](truck-management.controller.ts)
- [truck-negotiation](truck-negotiation.controller.ts)
- [truck-number](truck-number.controller.ts)
- [truck-number](truck-number-setting.controller.ts)
- [truck-qka](truck-qka.controller.ts)
- [truck-sell](truck-sell-buy-list.controller.ts)
- [user-management](user-management.controller.ts)
- [weekly-dispatch](weekly-dispatch-scheduler.controller.ts)
- [withdrawal.controller](withdrawal.controller.ts)

- [cargo-pattern](cargo-pattern-download.ts)


- [agency.controller](agency.controller.ts)
- [demand-list](demand-list-search.controller.ts)
- [mail-destination](mail-destination-management.controller.ts)
- [password-remind](password-remind.controller.ts)
- [service-setting](service-setting.controller.ts)
- [time-check](time-check.controller.ts)
- [tp-notice](tp-notice-info.controller.ts)
- [tp-terms](tp-terms-of-service.controller.ts)
- [tp-user](tp-user-management.controller.ts)
- [user-apply](user-apply.controller.ts)
- [web-push](web-push.controller.ts)

- [hr-grid](hr-grid-service.ts)




- [gen_cargos.ts](gen_cargos.ts)
- [gen_office.ts](gen_office.ts)
- [gen_supplier_auto.ts](gen_supplier_auto.ts)
- [gen_trucks.ts](gen_trucks.ts)
- [sales_cargos.ts](sales_cargos.ts)
- [sales_trucks.ts](sales_trucks.ts)


- [common-calculate](common-calculate-over-time.util.ts)
- [common-cargo](common-cargo-dispatch.util.ts)
- [common-hr](common-hr-auto-set-data.util.ts)
- [common-improvement](common-improvement-standards-2024revision.util.ts)
- [common-improvement](common-improvement-standards.util.ts)
- [company-info](company-info.util.ts)

- [driver-dao](driver-dao.util.ts)


- [ses.util](ses.util.ts)
- [variable-calculate](variable-calculate-term-over-time.util.ts)


- [challenge-authentication](challenge-authentication.util.ts)
- [hr-working](hr-working-data.util.ts)


- [compliance-alert](compliance-alert.util.ts)


- [admin-service](admin-service-claim.util.ts)
- [agency_master.util](agency_master.util.ts)
- [agreement.util](agreement.util.ts)
- [allowance-master](allowance-master.util.ts)
- [allowance-relation](allowance-relation-master.util.ts)
- [allowance-set](allowance-set-master.util.ts)
- [alternate-user](alternate-user.util.ts)
- [analysis-trade](analysis-trade-list.util.ts)
- [attendance-output](attendance-output.util.ts)
- [attendance.util](attendance.util.ts)
- [auto-complete](auto-complete-split.util.ts)
- [calculate-over](calculate-over-time.util.ts)
- [cargo-edit](cargo-edit.util.ts)
- [cargo-follow](cargo-follow-offer-list.util.ts)
- [cargo-info](cargo-info-excel.util.ts)
- [cargo-load](cargo-load-place.util.ts)
- [cargo-negotiation](cargo-negotiation-list.util.ts)
- [cargo-negotiation](cargo-negotiation.util.ts)
- [cargo-pattern](cargo-pattern-edit.util.ts)
- [cargo-register](cargo-register-file-import.util.ts)
- [cargo-sell](cargo-sell-buy-list.util.ts)
- [cargo.util](cargo.util.ts)
- [chip.util](chip.util.ts)
- [claim-details](claim-details-not-use-tumix.util.ts)
- [claim-details](claim-details.util.ts)
- [claim.util](claim.util.ts)
- [commission.util](commission.util.ts)
- [compliance-info](compliance-info-type.util.ts)
- [contract-request](contract-request.util.ts)
- [custom-attendance](custom-attendance-column.util.ts)
- [custom-filter](custom-filter.util.ts)
- [daily-work](daily-work.util.ts)
- [desktopnotice-management](desktopnotice-management.util.ts)
- [digitacho-management](digitacho-management.util.ts)
- [dispatch-cargo](dispatch-cargo-search-baloon.util.ts)
- [dispatch-chip](dispatch-chip.util.ts)
- [dispatch-daily](dispatch-daily-excel.util.ts)
- [dispatch-deck](dispatch-deck.util.ts)
- [dispatch-timeline](dispatch-timeline.util.ts)
- [dispatch-timeline](dispatch-timeline-zan.util.ts)
- [dispatch-weekly](dispatch-weekly-excel.util.ts)
- [driver-deck](driver-deck.util.ts)
- [drive-rec](drive-rec-allowance.util.ts)
- [drive-rec](drive-rec-base.util.ts)
- [drive-rec](drive-rec-fuel.util.ts)
- [drive-rec](drive-rec-highway.util.ts)
- [drive-rec](drive-rec-place.util.ts)
- [drive-rec](drive-rec-rest.util.ts)
- [drive-rec](drive-rec-truck.util.ts)
- [driver-management](driver-management.util.ts)
- [driver-movement](driver-movement-info.util.ts)
- [driver.util](driver.util.ts)
- [edit-log](edit-log.util.ts)
- [external-custom](external-custom-column.util.ts)
- [external-file](external-file-delete.util.ts)
- [file-upload](file-upload.util.ts)
- [generality.util](generality.util.ts)
- [hr-alert](hr-alert-2024revision.util.ts)
- [hr-analysis](hr-analysis.util.ts)
- [hr-compliance](hr-compliance-alert.util.ts)
- [hr-external](hr-external-custom-column.util.ts)
- [hr-grid](hr-grid-column.util.ts)
- [hr-modification](hr-modification-analysis.util.ts)
- [hr_modification_history.util](hr_modification_history.util.ts)
- [hr-move](hr-move-detail-data.util.ts)
- [hr-personal](hr-personal-2024revision.util.ts)
- [hr-shared](hr-shared-select-driver.util.ts)
- [improvement-standards](improvement-standards-mail-destination.util.ts)
- [improvement-standards](improvement-standards.util.ts)
- [it-tenko](it-tenko-setting.util.ts)
- [labor-regulations](labor-regulations-master.util.ts)
- [mail_group.util](mail_group.util.ts)
- [master-data](master-data.util.ts)
- [monthly-evaluation](monthly-evaluation-2024revision.util.ts)
- [monthly-evaluation](monthly-evaluation.util.ts)
- [negotiation-badge](negotiation-badge.util.ts)
- [notice-management](notice-management.util.ts)
- [notice.util](notice.util.ts)
- [ntfc.util](ntfc.util.ts)
- [operation-order](operation-order-info.util.ts)
- [operation-setting](operation-setting.util.ts)
- [operations-schedule](operations-schedule.util.ts)
- [operation-start](operation-start.util.ts)
- [paid-holiday](paid-holiday.util.ts)
- [password-remind](password-remind.util.ts)
- [payment-detail](payment-detail.util.ts)
- [payment.util](payment.util.ts)
- [personal-data](personal-data.util.ts)
- [receipt-sending](receipt-sending-item.util.ts)
- [receipt.util](receipt.util.ts)
- [request-group](request-group.util.ts)
- [review.util](review.util.ts)
- [rollcall-resetting](rollcall-resetting.util.ts)
- [salary-allowance](salary-allowance.util.ts)
- [service-claim](service-claim.util.ts)
- [service-setting](service-setting.util.ts)
- [shipping-contract](shipping-contract.util.ts)
- [shipping-request](shipping-request.util.ts)
- [show-cargo](show-cargo-util.ts)
- [standby-loading](standby-loading.util.ts)
- [supplier-register](supplier-register-file-import.util.ts)
- [tariff-info](tariff-info-master.util.ts)
- [tariff-master](tariff-master.util.ts)
- [tc-cargo](tc-cargo-negotiation.util.ts)
- [tc-cargo](tc-cargo-qka.util.ts)
- [tc-cargo](tc-cargo-regist.util.ts)
- [tc-carrier](tc-carrier-flame.util.ts)
- [tc-company](tc-company-introduction.util.ts)
- [tc-driver](tc-driver-file.util.ts)
- [tc-history](tc-history.util.ts)
- [tc-number](tc-number-information.util.ts)
- [tc-team](tc-team-management.util.ts)
- [truck-detail](truck-detail-edit.util.ts)
- [truck-detail](truck-detail.util.ts)
- [truck-follow](truck-follow-offer-list.util.ts)
- [truck-negotiation](truck-negotiation-list.util.ts)
- [truck-negotiation](truck-negotiation.util.ts)
- [truck-number](truck-number-setting-input-history.util.ts)
- [truck-number](truck-number-setting.util.ts)
- [truck-sell](truck-sell-buy-list.util.ts)
- [truck_type_master.util](truck_type_master.util.ts)
- [user-apply](user-apply.util.ts)
- [user-management](user-management.util.ts)
- [user-sort](user-sort-setting.util.ts)
- [variable-work](variable-work-schedulel.util.ts)
- [variable-work](variable-work-term-setting.util.ts)
- [variable-work](variable-work.util.ts)
- [weekly-dispatch](weekly-dispatch-scheduler.util.ts)
- [withdrawal.util](withdrawal.util.ts)


- [demand-list](demand-list-search.util.ts)
- [notice.util](notice.util.ts)
- [web-push](web-push.util.ts)