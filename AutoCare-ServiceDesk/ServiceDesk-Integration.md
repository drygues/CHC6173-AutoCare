# AutoCare-ServiceDesk | Task 2(b) integration notes

Use the three tabs of ServiceDesk-T2a.drawio together. Repeated names denote one component. The internal assignment processor is Scheduler within SchedulingService. Do not add a separate Dispatch microservice. Each client runs on the advisor device. The four services below run in Cloud (AutoCare SaaS). ServiceDeskDB is a relational database.

## Contract status

The team specified WorkOrderDetails.getWorkOrderValidationStatus(workOrderId, serviceAuthToken), the completed-order rule and the shared component names. This document proposes the remaining parameter details, error values and database schema for integration review. In particular, confirm email with Identity, the Job fields and claim semantics with Workshop, the issued quantities and prices with Inventory, and the settlement parameters with Payment. Strings identify entities and tokens. Times use UTC. Monetary amounts use decimal values in the invoice currency.

## Service catalogue

|Cloud microservice|Responsibility|Provides|Requires|
|---|---|---|---|
|BookingService|Appointment lifecycle and check-in|Booking, ActiveAppointments|CustomerVehicleLookup, WorkOrderCreation, WorkOrderDetails, ServiceDeskData|
|SchedulingService|Daily capacity and assignment requests|ScheduleManagement|WorkOrderDetails, TaskAssignments, SendServiceNotification, ServiceDeskData|
|BillingService|Issue invoices and reconcile confirmed payments|InvoiceManagement, InvoiceQuery, InvoiceSettlement, UnpaidInvoices|IssuedParts, WorkOrderDetails, ServiceDeskData|
|NotificationService|Advisor messages and owner inbox|ServiceMessaging, OwnerNotifications, SendServiceNotification|ServiceDeskData|

## Connector register

Each row identifies the requesting components, the provider and the operation signatures. Operation purposes and rejection rules follow the register.

|Interface|Provider|Consumers|Request and response|
|---|---|---|---|
|Authentication|IdentityService|DeskAccountClient|‘login(email,password) → Session’<br>‘logout(accessToken) → Void’|
|CustomerVehicleLookup|OwnerProfileService|BookingManagementClient|‘findOwnerAndVehicle(criteria) → Match[]’<br>‘getOwner(ownerId) → OwnerSummary’<br>‘getVehicle(vehicleId) → VehicleSummary’|
|Booking|BookingService|BookingManagementClient|‘findAvailableSlots(serviceTypeId,fromDateTime,toDateTime) → Slot[]’<br>‘createAppointment(ownerId,vehicleId,serviceTypeId,slotId,idempotencyKey) → Appointment’<br>‘change(appointmentId,slotId) → Appointment’<br>‘cancel(appointmentId) → Status’<br>‘checkIn(appointmentId) → WorkOrderId’<br>‘finish(appointmentId) → Status’|
|InvoiceManagement|BillingService|InvoiceManagementClient|‘issue(workOrderId) → Invoice’<br>‘getInvoice(ownerId,invoiceId) → Invoice’|
|ServiceMessaging|NotificationService|ServiceMessagingClient|‘send(ownerId,workOrderId,text) → Receipt’|
|ScheduleManagement|SchedulingService|ScheduleManagementClient|‘day(date) → Schedule’<br>‘assign(c: AssignCommand) → Result’|
|WorkOrderCreation|WorkOrderService|BookingService|‘createWorkOrder(appointmentId,vehicleId,serviceAuthToken) → WorkOrderId’|
|WorkOrderDetails|WorkOrderService|BookingService, SchedulingService, BillingService|‘getWorkOrderValidationStatus(workOrderId,serviceAuthToken) → Job’|
|TaskAssignments|WorkOrderService|SchedulingService|‘claim(job,mechanic,slot,revision) → Result’|
|IssuedParts|InventoryOperationsService|BillingService|‘listIssuedParts(workOrderId) → IssuedPart[]’|
|InvoiceSettlement|BillingService|PaymentService|‘settleInvoice(invoiceId,paymentId,amount,currency,serviceAuthToken) → SettlementResult’|
|Payment|PaymentService|InvoicePaymentClient|‘payInvoice(ownerId: String, invoiceId: String, amount: Decimal, currency: String, paymentToken: String) → PaymentResult’|
|ActiveAppointments|BookingService|VehicleProfileService|‘listActiveAppointmentsByVehicle(vehicleId) → ActiveAppointmentSummary[]’|
|UnpaidInvoices|BillingService|VehicleProfileService|‘listUnpaidInvoicesByVehicle(vehicleId) → InvoiceSummary[]’|
|InvoiceQuery|BillingService|InvoicePaymentClient|‘listInvoices(ownerId,vehicleId?,status?) → InvoiceSummary[]’<br>‘getInvoice(ownerId,invoiceId) → Invoice’|
|OwnerNotifications|NotificationService|ServiceUpdatesClient|‘listOwnerNotifications(ownerId,since?,unreadOnly?) → Notification[]’<br>‘markNotificationRead(notificationId) → Status’|
|CurrentSession|DeskAccountClient|BookingManagementClient, InvoiceManagementClient, ServiceMessagingClient, ScheduleManagementClient|‘getSession() → Session’|
|ServiceDeskData|ServiceDeskDB|BookingService, SchedulingService, BillingService, NotificationService|‘read(table,key) → Row’<br>‘save(table,row) → Status’|
|CustomerVehicleLookup|OwnerProfileService|BookingService|‘getVehicle(vehicleId) → VehicleSummary’<br>‘getOwner(ownerId) → OwnerSummary’|
|SendServiceNotification|NotificationService|SchedulingService|‘notify(workOrderId,eventId) → Receipt’|
|Booking|BookingService|ServiceBookingClient|‘findAvailableSlots(serviceTypeId,fromDateTime,toDateTime) → Slot[]’<br>‘createAppointment(ownerId,vehicleId,serviceTypeId,slotId,idempotencyKey) → Appointment’|

## Behaviour and rejection rules

1. Authentication and CurrentSession. Login uses email and password. A valid advisor receives Session(accessToken, role, expiresAt). Reject invalid credentials or an unauthorised role. getSession returns the current local session or none. Logout revokes accessToken and clears cached data. Server calls use separate service credentials.
2. CustomerVehicleLookup searches by criteria and retrieves owner and vehicle summaries by ID. Reject an archived vehicle, a missing record or mismatched ownership. Booking lists free slots in the requested interval. Create reserves a free slot once per idempotencyKey. Change moves an eligible appointment to a free slot. Cancel releases a booked slot. Reject conflicts or invalid state transitions.
3. Check-in calls WorkOrderCreation once logically per appointmentId. A repeat returns the same workOrderId. Store that link and set CHECKED_IN. For finish, BookingService reads WorkOrderDetails.getWorkOrderValidationStatus(workOrderId, serviceAuthToken). Only a linked COMPLETED order permits CHECKED_IN → FINISHED. Missing, unavailable or incomplete orders leave the appointment unchanged. ActiveAppointments lists BOOKED and CHECKED_IN rows by vehicle. A nonempty list blocks archiving.
4. ScheduleManagement.day reads the dated slots and allocations. AssignCommand(token, job, mechanic) uses job as workOrderId. SchedulingService obtains Job(id,state,slot,revision) through the same WorkOrderDetails operation. Reject invalid sessions, IDs or non-OPEN jobs. TaskAssignments.claim checks revision, duty and both uniqueness constraints atomically in Workshop. Assigned(id) is authoritative. Busy or Stale makes no change. Unavailable denotes a confirmed pre-write failure. Unknown requires reconciliation before retry. A separate notification worker reads confirmed assignments and requests notification. A failed delivery never reverses an assignment.
5. InvoiceManagement.issue verifies a completed order and reads IssuedParts. Each issued line supplies partId, quantity and unitSalePriceAtIssue. Multiply quantity by the historical sale price and add labour. Reject missing price data. Return the existing invoice on duplicate issue. getInvoice reads the authorised invoice. InvoiceQuery lists matching owner invoices, optionally filtered by vehicle and status. UnpaidInvoices returns outstanding summaries by vehicle and blocks archiving when nonempty.
6. InvoiceSettlement is provided by BillingService to PaymentService. Proposed signature: settleInvoice(invoiceId: String, paymentId: String, amount: Decimal, currency: String, serviceAuthToken: String) → SettlementResult. PaymentService first verifies the payment. Billing validates caller, invoice, exact total and currency. Atomically record paymentId and mark PAID. Return Settled(invoiceId,paymentId) on first success or identical replay. Reject Forbidden, NotFound, AmountMismatch, CurrencyMismatch, PaymentConflict or AlreadyPaid without mutation.

   PaymentService provides the Owner-facing Payment interface consumed by InvoicePaymentClient. It owns payment records and generates paymentId. Where required, it validates the owner, invoice, amount and currency through BillingService via InvoiceQuery.getInvoice(ownerId, invoiceId) before capture. A failed validation stops the payment. PaymentService uses paymentToken to capture payment through the external Payment Gateway and does not store raw card data.

   Payment.payInvoice returns PaymentResult { paymentId, invoiceId, status }. Only a confirmed capture triggers BillingService.InvoiceSettlement.settleInvoice with that same paymentId. BillingService provides InvoiceSettlement and PaymentService consumes it. Owner clients never call it directly. A declined payment leaves the invoice unpaid. If settlement fails transiently after capture, PaymentService keeps settlement pending and retries only settleInvoice with the same paymentId. It does not repeat the charge. A successful settlement or identical replay completes the payment record.

7. ServiceMessaging.send stores an advisor update for the associated owner. Reject empty text or an unrelated owner. SendServiceNotification.notify deduplicates on eventId. Both return a receipt with notificationId. OwnerNotifications lists messages since the supplied time with optional unread filtering. Marking an owned item read twice succeeds without another update. Reject foreign IDs.
8. ServiceDeskData.read returns a keyed record or Missing. save persists an authorised row or returns Conflict. Enforce table ownership and unique keys. Cross-service IDs below are logical references, not direct access to another database.

## ServiceDeskDB | table ownership

|Writer|Table|Fields and constraints|
|---|---|---|
|BookingService|Appointments|appointmentId PK, ownerId, vehicleId, serviceTypeId, slotId, status, idempotencyKey UNIQUE, workOrderId UNIQUE nullable|
|SchedulingService|Slots|slotId PK, startUtc, endUtc, capacity|
|SchedulingService|AssignmentView|allocationId PK, workOrderId UNIQUE, mechanicId, slotId FK Slots, revision, syncedAt. Workshop remains authoritative.|
|BillingService|Invoices|invoiceId PK, workOrderId UNIQUE, ownerId, vehicleId, labour, total, currency, status|
|BillingService|InvoiceLines|invoiceId FK Invoices, lineNo, partId, quantity, unitSalePriceAtIssue. PK (invoiceId,lineNo)|
|BillingService|Settlements|paymentId PK, invoiceId UNIQUE FK Invoices, amount, currency, confirmedAt|
|NotificationService|Notifications|notificationId PK, eventId UNIQUE nullable, ownerId, workOrderId, text, sentAt, readAt|

The shared IdentityService and PaymentService remain single cloud components. PaymentService provides Payment to InvoicePaymentClient and requires InvoiceSettlement from BillingService. OwnerDB, WorkOrderDB and InventoryDB remain outside ServiceDesk ownership. These notes are the ServiceDesk contribution to TeamPart, not the complete group report.
