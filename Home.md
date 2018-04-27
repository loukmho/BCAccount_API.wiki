# BCAccount_API

# Data Dict

## Module Sale

## 1.BCArInvoice ขายสินค้า
### Model
```
type ArInvoice struct {
	SaveFrom         int                     `json:"save_from" db:"SaveFrom"`
	Source           int                     `json:"source" db:"Source"`
	DocNo            string                  `json:"doc_no" db:"DocNo"`
	DocDate          string                  `json:"doc_date" db:"DocDate"`
	InvOutPutTax
	InvCustomer
	InvSaleMan
	CreatorCode      string                  `json:"creator_code" db:"CreatorCode"`
	CreateDateTime   string                  `json:"create_date_time" db:"CreateDateTime"`
	LastEditorCode   string                  `json:"last_editor_code" db:"LastEditorCode"`
	LastEditDateT    string                  `json:"last_edit_date_t" db:"LastEditDateT"`
	TaxType          int                     `json:"tax_type" db:"TaxType"`
	DepartCode       string                  `json:"depart_code" db:"DepartCode"`
	CreditDay        int                     `json:"credit_day" db:"CreditDay"`
	DeliveryDay      int                     `json:"delivery_day" db:"DeliveryDay"`
	DeliveryDate     string                  `json:"delivery_date" db:"DeliveryDate"`
	DueDate          string                  `json:"due_date" db:"DueDate"`
	PayBillDate      string                  `json:"pay_bill_date" db:"PayBillDate"`
	TaxRate          float64                 `json:"tax_rate" db:"TaxRate"`
	IsConfirm        int                     `json:"is_confirm" db:"IsConfirm"`
	MyDescription    string                  `json:"my_description" db:"MyDescription"`
	BillType         int                     `json:"bill_type" db:"BillType"`
	BillGroup        string                  `json:"bill_group" db:"BillGroup"`
	RefDocNo         string                  `json:"ref_doc_no" db:"RefDocNo"`
	DeliveryAddr     string                  `json:"delivery_addr" db:"DeliveryAddr"`
	ContactCode      string                  `json:"contact_code" db:"ContactCode"`
	SumOfItemAmount  float64                 `json:"sum_of_item_amount" db:"SumOfItemAmount"`
	DiscountWord     string                  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount   float64                 `json:"discount_amount" db:"DiscountAmount"`
	AfterDiscount    float64                 `json:"after_discount" db:"AfterDiscount"`
	BeforeTaxAmount  float64                 `json:"before_tax_amount" db:"BeforeTaxAmount"`
	TaxAmount        float64                 `json:"tax_amount" db:"TaxAmount"`
	TotalAmount      float64                 `json:"total_amount" db:"TotalAmount"`
	ZeroTaxAmount    float64                 `json:"zero_tax_amount" db:"ZeroTaxAmount"`
	ExceptTaxAmount  float64                 `json:"except_tax_amount" db:"ExceptTaxAmount"`
	SumCashAmount    float64                 `json:"sum_cash_amount" db:"SumCashAmount"`
	SumChqAmount     float64                 `json:"sum_chq_amount" db:"SumChqAmount"`
	SumCreditAmount  float64                 `json:"sum_credit_amount" db:"SumCreditAmount"`
	SumBankAmount    float64                 `json:"sum_bank_amount" db:"SumBankAmount"`
	DepositIncTax    int                     `json:"deposit_inc_tax" db:"DepositIncTax"`
	SumOfDeposit1    float64                 `json:"sum_of_deposit_1" db:"SumOfDeposit1"`
	SumOfDeposit2    float64                 `json:"sum_of_deposit_2" db:"SumOfDeposit2"`
	SumOfWTax        float64                 `json:"sum_of_w_tax" db:"SumOfWTax"`
	NetDebtAmount    float64                 `json:"net_debt_amount" db:"NetDebtAmount"`
	HomeAmount       float64                 `json:"home_amount" db:"HomeAmount"`
	OtherIncome      float64                 `json:"other_income" db:"OtherIncome"`
	OtherExpense     float64                 `json:"other_expense" db:"OtherExpense"`
	ExcessAmount1    float64                 `json:"excess_amount_1" db:"ExcessAmount1"`
	ExcessAmount2    float64                 `json:"excess_amount_2" db:"ExcessAmount2"`
	BillBalance      float64                 `json:"bill_balance" db:"BillBalance"`
	CurrencyCode     string                  `json:"currency_code" db:"CurrencyCode"`
	ExchangeRate     float64                 `json:"exchange_rate" db:"ExchangeRate"`
	GLFormat         string                  `json:"gl_format" db:"GLFormat"`
	IsCancel         int                     `json:"is_cancel" db:"IsCancel"`
	IsCompleteSave   int                     `json:"is_complete_save" db:"IsCompleteSave"`
	AllocateCode     string                  `json:"allocate_code" db:"AllocateCode"`
	ProjectCode      string                  `json:"project_code" db:"ProjectCode"`
	RecurName        string                  `json:"recur_name" db:"RecurName"`
	ConfirmCode      string                  `json:"confirm_code" db:"ConfirmCode"`
	ConfirmDateTime  string                  `json:"confirm_date_time" db:"ConfirmDateTime"`
	CancelCode       string                  `json:"cancel_code" db:"CancelCode"`
	CancelDateTime   string                  `json:"cancel_date_time" db:"CancelDateTime"`
	IsConditionSend  int                     `json:"is_condition_send" db:"IsConditionSend"`
	PayBillAmount    float64                 `json:"pay_bill_amount" db:"PayBillAmount"`
	SORefNo          string                  `json:"so_ref_no" db:"SORefNo"`
	HoldingStatus    int                     `json:"holding_status" db:"HoldingStatus"`
	PosStatus        int                     `json:"pos_status" db:"PosStatus"`
	CreditBaseAmount float64                 `json:"credit_base_amount" db:"CreditBaseAmount"`
	UserCode         string                  `json:"user_code" db:"UserCode"`
	Pos
	ListInvRecMoney
	Subs             []*InvItem              `json:"subs"`
	Deps             []*ListInvArDepositUsed `json:"deps"`
	Cdcs             []*ListInvCreditCard    `json:"cdcs"`
	Chqs             []*ListInvChqIn         `json:"chqs"`
}

type InvOutPutTax struct {
	TaxNo    string `json:"tax_no" db:"TaxNo"`
	TaxDate  string `json:"tax_date" db:"TaxDate"`
	BookCode string `json:"book_code" db:"BookCode"`
}

type InvCustomer struct {
	ArCode string `json:"ar_code" db:"ArCode"`
	ArName string `json:"ar_name" db:"ArName"`
}

type InvSaleMan struct {
	SaleCode string `json:"sale_code" db:"SaleCode"`
	SaleName string `json:"sale_name" db:"SaleName"`
}

type Pos struct {
	ShiftCode     string  `json:"shiftcode" db:"ShiftCode"`
	CashierCode   string  `json:"cashier_code" db:"CashierCode"`
	ShiftNo       string  `json:"shift_no" db:"ShiftNo"`
	MachineNo     string  `json:"machine_no" db:"MachineNo"`
	MachineCode   string  `json:"machine_code" db:"MachineCode"`
	BillTime      string  `json:"bill_time" db:"BillTime"`
	CoupongAmount float64 `json:"coupong_amount" db:"CoupongAmount"`
	ChangeAmount  float64 `json:"change_amount" db:"ChangeAmount"`
	ChargeAmount  float64 `json:"charge_amount" db:"ChargeAmount"`
	GrandTotal    float64 `json:"grand_total" db:"GrandTotal"`
}

type InvItem struct {
	MyType          int     `json:"my_type" db:"MyType"`
	ItemCode        string  `json:"item_code" db:"ItemCode"`
	MyDescription   string  `json:"my_description" db:"MyDescription"`
	ItemName        string  `json:"item_name" db:"ItemName"`
	WHCode          string  `json:"wh_code" db:"WHCode"`
	ShelfCode       string  `json:"shelf_code" db:"ShelfCode"`
	CNQty           float64 `json:"cn_qty" db:"CNQty"`
	Qty             float64 `json:"qty" db:"Qty"`
	Price           float64 `json:"price" db:"Price"`
	DiscountWord    string  `json:"discount_word" db:"DiscountWord"`
	DiscountAmount  float64 `json:"discount_amount" db:"DiscountAmount"`
	Amount          float64 `json:"amount" db:"Amount"`
	NetAmount       float64 `json:"net_amount" db:"NetAmount"`
	HomeAmount      float64 `json:"home_amount" db:"HomeAmount"`
	SumOfCost       float64 `json:"sum_of_cost" db:"SumOfCost"`
	BalanceAmount   float64 `json:"balance_amount" db:"BalanceAmount"`
	UnitCode        string  `json:"unit_code" db:"UnitCode"`
	SORefNo         string  `json:"so_ref_no" db:"SORefNo"`
	PORefNo         string  `json:"po_ref_no" db:"PORefNo"`
	LineNumber      int     `json:"line_number" db:"LineNumber"`
	RefLineNumber   int     `json:"ref_line_number" db:"RefLineNumber"`
	IsCancel        int     `json:"is_cancel" db:"IsCancel"`
	BarCode         string  `json:"bar_code" db:"BarCode"`
	PosStatus       int     `json:"posstatus" db:"PosStatus"`
	IsConditionSend int     `json:"is_condition_send" db:"IsConditionSend"`
	AverageCost     float64 `json:"averagecost" db:"AverageCost"`
	LotNumber       string  `json:"lot_number" db:"LotNumber"`
	StockType       int     `json:"stock_type" db:"StockType"`
	PackingRate1    float64 `json:"packing_rate_1" db:"PackingRate1"`
	PackingRate2    float64 `json:"packing_rate_2" db:"PackingRate2"`
}

type ListInvRecMoney struct {
	CreditType     string `json:"credit_type" db:"CreditType"`
	ConfirmNo      string `json:"confirm_no" db:"ConfirmNo"`
	CreditRefNo    string `json:"credit_ref_no" db:"CreditRefNo"`
	CreditDueDate  string `json:"credit_due_date" db:"CreditDueDate"`
	BankCode       string `json:"bank_code" db:"BookCode"`
	BankBranchCode string `json:"bank_branch_code" db:"BankBranchCode"`
	BankRefNo      string `json:"bank_ref_no" db:"BankRefNo"`
	TransBankDate  string `json:"trans_bank_date" db:"TransBankDate"`
	RefDate        string `json:"ref_date" db:"RefDate"`
}

type ListInvArDepositUsed struct {
	DepositNo  string  `json:"deposit_no" db:"DepositNo"`
	Balance    float64 `json:"balance" db:"Balance"`
	Amount     float64 `json:"amount" db:"Amount"`
	NetAmount  float64 `json:"net_amount" db:"NetAmount"`
	LineNumber int     `json:"line_number" db:"LineNumber"`
}

type ListInvChqIn struct {
	ChqNumber      string  `json:"chq_number" db:"ChqNumber"`
	BankCode       string  `json:"bank_code" db:"BankCode"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	Status         int     `json:"status" db:"Status"`
	Amount         float64 `json:"amount" db:"Amount"`
	Balance        float64 `json:"balance" db:"Balance"`
	RefChqRowOrder int     `json:"ref_chq_row_order" db:"RefChqRowOrder"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
}

type ListInvCreditCard struct {
	BankCode       string  `json:"bank_code" db:"BankCode"`
	CreditCardNo   string  `json:"credit_card_no" db:"CreditCardNo"`
	ReceiveDate    string  `json:"receive_date" db:"ReceiveDate"`
	DueDate        string  `json:"due_date" db:"DueDate"`
	BookNo         string  `json:"book_no" db:"BookNo"`
	Status         int     `json:"status" db:"Status"`
	StatusDate     string  `json:"status_date" db:"StatusDate"`
	StatusDocNo    string  `json:"status_doc_no" db:"StatusDocNo"`
	BankBranchCode string  `json:"bank_branch_code" db:"BankBranchCode"`
	Amount         float64 `json:"amount" db:"Amount"`
	MyDescription  string  `json:"my_description" db:"MyDescription"`
	CreditType     string  `json:"credit_type" db:"CreditType"`
	ConfirmNo      string  `json:"confirm_no" db:"ConfirmNo"`
	ChargeAmount   float64 `json:"charge_amount" db:"ChargeAmount"`
}
```	



