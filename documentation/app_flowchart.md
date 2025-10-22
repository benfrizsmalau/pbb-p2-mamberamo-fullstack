flowchart TD
    Start[Start] --> SignIn[Sign In Or Sign Up]
    SignIn --> Auth[Authenticate User]
    Auth --> RoleCheck{Check User Role}
    RoleCheck -->|Taxpayer| WPPortal[WP Portal Dashboard]
    RoleCheck -->|Admin| AdminPortal[Admin Portal Dashboard]
    WPPortal --> WPViewSPPT[View Tax Bills]
    WPPortal --> WPViewPayment[View Payment History]
    WPPortal --> WPServiceForm[Submit Service Request]
    WPViewSPPT --> WPPay[Initiate Payment]
    WPPay --> PaymentGateway[Process Payment]
    PaymentGateway --> PaymentNotification[Receive Payment Notification]
    PaymentNotification --> WPPortal
    AdminPortal --> ManageTP[Manage Taxpayers]
    AdminPortal --> ManagePO[Manage Property Objects]
    AdminPortal --> CalcEngine[Run Tax Calculation Engine]
    CalcEngine --> GenerateSPPT[Generate eSPPT]
    GenerateSPPT --> AdminPortal
    AdminPortal --> Reconcile[Reconcile Payments]
    AdminPortal --> Reports[View Reports And Analytics]
    WPServiceForm --> AdminPortal
    WPPortal --> Logout[Logout]
    AdminPortal --> Logout