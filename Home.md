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

It follows below a list of the files with queries that were impacted by the version update:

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


- [sequelize-hook](sequelize-hook.ts.md)
- [sequelize.ts](sequelize.ts.md)

- [common-hr](common-hr-auto-set-data.ts.md)

- [admin-service](admin-service-claim.controller.ts.md)
- [data-interface](data-interface.mysql.controller.ts.md)
- [driver-achieve](driver-achieve.controller.ts.md)
- [driver-auth](driver-auth.controller.ts.md)
- [driver-fieldshared](driver-fieldshared.controller.ts.md)
- [driver-message](driver-message.controller.ts.md)
- [driver-news](driver-news.controller.ts.md)
- [driver-operation](driver-operation.controller.ts.md)
- [driver-photo](driver-photo.controller.ts.md)
- [driver-place](driver-place.controller.ts.md)
- [driver-profile](driver-profile.controller.ts.md)
- [driver-push](driver-push.controller.ts.md)
- [driver-read](driver-read.controller.ts.md)
- [driver-record](driver-record.controller.ts.md)
- [driver-schedule](driver-schedule.controller.ts.md)
- [driver-trouble](driver-trouble.controller.ts.md)
- [driver-truck](driver-truck.controller.ts.md)

- [generality.controller](generality.controller.ts.md)
- [notification.controller](notification.controller.ts.md)
- [personal-data](personal-data.controller.ts.md)

- [ta-applied](ta-applied-details.controller.ts.md)
- [ta-desktopnotice](ta-desktopnotice-management-controller.ts.md)
- [ta-notice](ta-notice-management-controller.ts.md)
- [test-data](test-data.controller.ts.md)


- [hr-working](hr-working-data.controller.ts.md)


- [agreement.controller](agreement.controller.ts.md)
- [alternate-user](alternate-user.controller.ts.md)
- [attendance.controller](attendance.controller.ts.md)
- [bill-output](bill-output.controller.ts.md)
- [cargo-dispatch](cargo-dispatch-deck-add-driver.controller.ts.md)
- [cargo-no](cargo-no-cargo.ts.md)
- [cargo-pattern](cargo-pattern-controller.ts.md)
- [cargo-sell](cargo-sell-buy-list.controller.ts.md)
- [cargo-using](cargo-using-token.ts.md)
- [claim.controller](claim.controller.ts.md)
- [compliance-info](compliance-info-type.controller.ts.md)
- [custom-filter](custom-filter.controller.ts.md)

- [digitacho-management](digitacho-management.controller.ts.md)
- [dispatch-cargo](dispatch-cargo-search-balloon.controller.ts.md)
- [dispatch-chip](dispatch-chip.controller.ts.md)
- [dispatch-daily](dispatch-daily-list.controller.ts.md)
- [dispatch-deck](dispatch-deck.controller.ts.md)
- [dispatch-timeline](dispatch-timeline.controller.ts.md)
- [dispatch-weekly](dispatch-weekly-list.controller.ts.md)
- [driver-deck](driver-deck.controller.ts.md)
- [driver-management](driver-management.controller.ts.md)
- [file-download](file-download.controller.ts.md)
- [file-upload](file-upload.controller.ts.md)
- [hr-alert](hr-alert-2024revision.controller.ts.md)
- [hr-alert](hr-alert.controller.ts.md)
- [hr-alert](hr-alert-list.controller.ts.md)
- [hr-allowance](hr-allowance.controller.ts.md)
- [hr-allowance](hr-allowance-edit.controller.ts.md)
- [hr-allowance](hr-allowance-set.controller.ts.md)
- [hr-analysis](hr-analysis.controller.ts.md)
- [hr-attendance](hr-attendance.controller.ts.md)
- [hr-attendance](hr-attendance-output.controller.ts.md)
- [hr-chart](hr-chart.controller.ts.md)
- [hr-commission](hr-commission.controller.ts.md)
- [hr-custom](hr-custom-attendance-column.controller.ts.md)
- [hr-daily](hr-daily-report.controller.ts.md)
- [hr-daily](hr-daily-work.controller.ts.md)
- [hr-external](hr-external-custom-column.controller.ts.md)
- [hr-external](hr-external-file-delete.controller.ts.md)
- [hr-external](hr-external-output-pattern.controller.ts.md)
- [hr-fuel](hr-fuel.controller.ts.md)
- [hr-highway](hr-highway.controller.ts.md)
- [hr-improvement](hr-improvement-grid.controller.ts.md)
- [hr-improvement](hr-improvement-standards.controller.ts.md)
- [hr-labor](hr-labor-regulations.controller.ts.md)
- [hr-labor](hr-labor-regulations-edit.controller.ts.md)
- [hr-mail](hr-mail-destination.controller.ts.md)
- [hr-mail](hr-mail-group.controller.ts.md)
- [hr-modification](hr-modification-analysis.controller.ts.md)
- [hr-monthly](hr-monthly-report.controller.ts.md)
- [hr-move](hr-move-detail-data.controller.ts.md)
- [hr-operation](hr-operation.controller.ts.md)
- [hr-output](hr-output.controller.ts.md)
- [hr-over](hr-over-time-list.controller.ts.md)
- [hr-personal](hr-personal-2024revision.controller.ts.md)
- [hr-personal](hr-personal.controller.ts.md)
- [hr-place](hr-place.controller.ts.md)
- [hr-rest](hr-rest.controller.ts.md)
- [hr-rollcall](hr-rollcall-resetting.controller.ts.md)
- [hr-salary](hr-salary-allowance.controller.ts.md)
- [hr-shared](hr-shared-select-driver.controller.ts.md)
- [hr-summary](hr-summary.controller.ts.md)
- [hr-tariff](hr-tariff.controller.ts.md)
- [hr-tariff](hr-tariff-info.controller.ts.md)
- [hr-variable](hr-variable-work.controller.ts.md)
- [hr-variable](hr-variable-work-schedule.controller.ts.md)
- [hr-variable](hr-variable-work-term-setting.controller.ts.md)
- [master-data](master-data.contorller.ts.md)
- [monthly-evaluation](monthly-evaluation-2024revision.controller.ts.md)
- [monthly-evaluation](monthly-evaluation.controller.ts.md)
- [navigation-history](navigation-history.controller.ts.md)
- [negotiation-badge](negotiation-badge.controller.ts.md)
- [operation-order](operation-order-output.controller.ts.md)
- [operations-schedule](operations-schedule.controller.ts.md)
- [paid-holiday](paid-holiday.controller.ts.md)
- [payment.controller](payment.controller.ts.md)
- [productivity.controller](productivity.controller.ts.md)
- [receipt-sending](receipt-sending-item.controller.ts.md)
- [request-group](request-group.controller.ts.md)
- [review.controller](review.controller.ts.md)
- [service-claim](service-claim.controller.ts.md)
- [shipping-order](shipping-order.controller.ts.md)
- [standby-loading](standby-loading.controller.ts.md)
- [supplier.controller2](supplier.controller2.ts.md)
- [supplier.controller](supplier.controller.ts.md)
- [ta-apply](ta-apply.ts.md)
- [tc-cargo](tc-cargo-edit.controller.ts.md)
- [tc-cargo](tc-cargo-negotiation.controller.ts.md)
- [tc-cargo](tc-cargo-pattern-edit.controller.ts.md)
- [tc-cargo](tc-cargo-qka.controller.ts.md)
- [tc-cargo](tc-cargo-regist.controller.ts.md)
- [tc-cargo](tc-cargo-register-file-import.controller.ts.md)
- [tc-carrier](tc-carrier-flame.contorller.ts.md)
- [tc-company](tc-company-info-management-it-tenko.controller.ts.md)
- [tc-driver](tc-driver-file.controller.ts.md)
- [tc-driver](tc-driver-movement-info.controller.ts.md)
- [tc-driver](tc-driver-notice.controller.ts.md)
- [tc-history](tc-history.controller.ts.md)
- [tc-notice](tc-notice-carrier-info.controller.ts.md)
- [tc-number](tc-number-information.controller.ts.md)
- [tc-one](tc-one-time-password.controller.ts.md)
- [tc-supplier](tc-supplier-register-file-import.controller.ts.md)
- [tc-team](tc-team-management.ts.md)
- [truck-detail](truck-detail.controller.ts.md)
- [truck-detail](truck-detail-edit.controller.ts.md)
- [truck-management](truck-management.controller.ts.md)
- [truck-negotiation](truck-negotiation.controller.ts.md)
- [truck-number](truck-number.controller.ts.md)
- [truck-number](truck-number-setting.controller.ts.md)
- [truck-qka](truck-qka.controller.ts.md)
- [truck-sell](truck-sell-buy-list.controller.ts.md)
- [user-management](user-management.controller.ts.md)
- [weekly-dispatch](weekly-dispatch-scheduler.controller.ts.md)
- [withdrawal.controller](withdrawal.controller.ts.md)

- [cargo-pattern](cargo-pattern-download.ts.md)


- [agency.controller](agency.controller.ts.md)
- [demand-list](demand-list-search.controller.ts.md)
- [mail-destination](mail-destination-management.controller.ts.md)
- [password-remind](password-remind.controller.ts.md)
- [service-setting](service-setting.controller.ts.md)
- [time-check](time-check.controller.ts.md)
- [tp-notice](tp-notice-info.controller.ts.md)
- [tp-terms](tp-terms-of-service.controller.ts.md)
- [tp-user](tp-user-management.controller.ts.md)
- [user-apply](user-apply.controller.ts.md)
- [web-push](web-push.controller.ts.md)

- [hr-grid](hr-grid-service.ts.md)




- [gen_cargos.ts](gen_cargos.ts.md)
- [gen_office.ts](gen_office.ts.md)
- [gen_supplier_auto.ts](gen_supplier_auto.ts.md)
- [gen_trucks.ts](gen_trucks.ts.md)
- [sales_cargos.ts](sales_cargos.ts.md)
- [sales_trucks.ts](sales_trucks.ts.md)


- [common-calculate](common-calculate-over-time.util.ts.md)
- [common-cargo](common-cargo-dispatch.util.ts.md)
- [common-hr](common-hr-auto-set-data.util.ts.md)
- [common-improvement](common-improvement-standards-2024revision.util.ts.md)
- [common-improvement](common-improvement-standards.util.ts.md)
- [company-info](company-info.util.ts.md)

- [driver-dao](driver-dao.util.ts.md)


- [ses.util](ses.util.ts.md)
- [variable-calculate](variable-calculate-term-over-time.util.ts.md)


- [challenge-authentication](challenge-authentication.util.ts.md)
- [hr-working](hr-working-data.util.ts.md)


- [compliance-alert](compliance-alert.util.ts.md)


- [admin-service](admin-service-claim.util.ts.md)
- [agency_master.util](agency_master.util.ts.md)
- [agreement.util](agreement.util.ts.md)
- [allowance-master](allowance-master.util.ts.md)
- [allowance-relation](allowance-relation-master.util.ts.md)
- [allowance-set](allowance-set-master.util.ts.md)
- [alternate-user](alternate-user.util.ts.md)
- [analysis-trade](analysis-trade-list.util.ts.md)
- [attendance-output](attendance-output.util.ts.md)
- [attendance.util](attendance.util.ts.md)
- [auto-complete](auto-complete-split.util.ts.md)
- [calculate-over](calculate-over-time.util.ts.md)
- [cargo-edit](cargo-edit.util.ts.md)
- [cargo-follow](cargo-follow-offer-list.util.ts.md)
- [cargo-info](cargo-info-excel.util.ts.md)
- [cargo-load](cargo-load-place.util.ts.md)
- [cargo-negotiation](cargo-negotiation-list.util.ts.md)
- [cargo-negotiation](cargo-negotiation.util.ts.md)
- [cargo-pattern](cargo-pattern-edit.util.ts.md)
- [cargo-register](cargo-register-file-import.util.ts.md)
- [cargo-sell](cargo-sell-buy-list.util.ts.md)
- [cargo.util](cargo.util.ts.md)
- [chip.util](chip.util.ts.md)
- [claim-details](claim-details-not-use-tumix.util.ts.md)
- [claim-details](claim-details.util.ts.md)
- [claim.util](claim.util.ts.md)
- [commission.util](commission.util.ts.md)
- [compliance-info](compliance-info-type.util.ts.md)
- [contract-request](contract-request.util.ts.md)
- [custom-attendance](custom-attendance-column.util.ts.md)
- [custom-filter](custom-filter.util.ts.md)
- [daily-work](daily-work.util.ts.md)
- [desktopnotice-management](desktopnotice-management.util.ts.md)
- [digitacho-management](digitacho-management.util.ts.md)
- [dispatch-cargo](dispatch-cargo-search-baloon.util.ts.md)
- [dispatch-chip](dispatch-chip.util.ts.md)
- [dispatch-daily](dispatch-daily-excel.util.ts.md)
- [dispatch-deck](dispatch-deck.util.ts.md)
- [dispatch-timeline](dispatch-timeline.util.ts.md)
- [dispatch-timeline](dispatch-timeline-zan.util.ts.md)
- [dispatch-weekly](dispatch-weekly-excel.util.ts.md)
- [driver-deck](driver-deck.util.ts.md)
- [drive-rec](drive-rec-allowance.util.ts.md)
- [drive-rec](drive-rec-base.util.ts.md)
- [drive-rec](drive-rec-fuel.util.ts.md)
- [drive-rec](drive-rec-highway.util.ts.md)
- [drive-rec](drive-rec-place.util.ts.md)
- [drive-rec](drive-rec-rest.util.ts.md)
- [drive-rec](drive-rec-truck.util.ts.md)
- [driver-management](driver-management.util.ts.md)
- [driver-movement](driver-movement-info.util.ts.md)
- [driver.util](driver.util.ts.md)
- [edit-log](edit-log.util.ts.md)
- [external-custom](external-custom-column.util.ts.md)
- [external-file](external-file-delete.util.ts.md)
- [file-upload](file-upload.util.ts.md)
- [generality.util](generality.util.ts.md)
- [hr-alert](hr-alert-2024revision.util.ts.md)
- [hr-analysis](hr-analysis.util.ts.md)
- [hr-compliance](hr-compliance-alert.util.ts.md)
- [hr-external](hr-external-custom-column.util.ts.md)
- [hr-grid](hr-grid-column.util.ts.md)
- [hr-modification](hr-modification-analysis.util.ts.md)
- [hr_modification_history.util](hr_modification_history.util.ts.md)
- [hr-move](hr-move-detail-data.util.ts.md)
- [hr-personal](hr-personal-2024revision.util.ts.md)
- [hr-shared](hr-shared-select-driver.util.ts.md)
- [improvement-standards](improvement-standards-mail-destination.util.ts.md)
- [improvement-standards](improvement-standards.util.ts.md)
- [it-tenko](it-tenko-setting.util.ts.md)
- [labor-regulations](labor-regulations-master.util.ts.md)
- [mail_group.util](mail_group.util.ts.md)
- [master-data](master-data.util.ts.md)
- [monthly-evaluation](monthly-evaluation-2024revision.util.ts.md)
- [monthly-evaluation](monthly-evaluation.util.ts.md)
- [negotiation-badge](negotiation-badge.util.ts.md)
- [notice-management](notice-management.util.ts.md)
- [notice.util](notice.util.ts.md)
- [ntfc.util](ntfc.util.ts.md)
- [operation-order](operation-order-info.util.ts.md)
- [operation-setting](operation-setting.util.ts.md)
- [operations-schedule](operations-schedule.util.ts.md)
- [operation-start](operation-start.util.ts.md)
- [paid-holiday](paid-holiday.util.ts.md)
- [password-remind](password-remind.util.ts.md)
- [payment-detail](payment-detail.util.ts.md)
- [payment.util](payment.util.ts.md)
- [personal-data](personal-data.util.ts.md)
- [receipt-sending](receipt-sending-item.util.ts.md)
- [receipt.util](receipt.util.ts.md)
- [request-group](request-group.util.ts.md)
- [review.util](review.util.ts.md)
- [rollcall-resetting](rollcall-resetting.util.ts.md)
- [salary-allowance](salary-allowance.util.ts.md)
- [service-claim](service-claim.util.ts.md)
- [service-setting](service-setting.util.ts.md)
- [shipping-contract](shipping-contract.util.ts.md)
- [shipping-request](shipping-request.util.ts.md)
- [show-cargo](show-cargo-util.ts.md)
- [standby-loading](standby-loading.util.ts.md)
- [supplier-register](supplier-register-file-import.util.ts.md)
- [tariff-info](tariff-info-master.util.ts.md)
- [tariff-master](tariff-master.util.ts.md)
- [tc-cargo](tc-cargo-negotiation.util.ts.md)
- [tc-cargo](tc-cargo-qka.util.ts.md)
- [tc-cargo](tc-cargo-regist.util.ts.md)
- [tc-carrier](tc-carrier-flame.util.ts.md)
- [tc-company](tc-company-introduction.util.ts.md)
- [tc-driver](tc-driver-file.util.ts.md)
- [tc-history](tc-history.util.ts.md)
- [tc-number](tc-number-information.util.ts.md)
- [tc-team](tc-team-management.util.ts.md)
- [truck-detail](truck-detail-edit.util.ts.md)
- [truck-detail](truck-detail.util.ts.md)
- [truck-follow](truck-follow-offer-list.util.ts.md)
- [truck-negotiation](truck-negotiation-list.util.ts.md)
- [truck-negotiation](truck-negotiation.util.ts.md)
- [truck-number](truck-number-setting-input-history.util.ts.md)
- [truck-number](truck-number-setting.util.ts.md)
- [truck-sell](truck-sell-buy-list.util.ts.md)
- [truck_type_master.util](truck_type_master.util.ts.md)
- [user-apply](user-apply.util.ts.md)
- [user-management](user-management.util.ts.md)
- [user-sort](user-sort-setting.util.ts.md)
- [variable-work](variable-work-schedulel.util.ts.md)
- [variable-work](variable-work-term-setting.util.ts.md)
- [variable-work](variable-work.util.ts.md)
- [weekly-dispatch](weekly-dispatch-scheduler.util.ts.md)
- [withdrawal.util](withdrawal.util.ts.md)


- [demand-list](demand-list-search.util.ts.md)
- [notice.util](notice.util.ts.md)
- [web-push](web-push.util.ts.md)