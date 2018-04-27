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
	
## Field            Data Type               คำอธิบาย

RowOrder	    int	Identity Field
DocNo	            varchar(20)	            เลขที่ใบมัดจำ
DocDate	            datetime	            วันที่ใบมัดจำ
TaxDate	            datetime	            วันที่ลงภาษี
TaxType	            int	                    ประเภทภาษี 0=แยกนอก 1= รวมใน 2=ภาษีอัตราศูนย์
TaxNo	            varchar(20)	            เลขที่ใบมัดจำ
ArCode	            varchar(20)	            รหัสลูกค้า
ArName	            varchar(255)	    ชื่อลูกค้า
DepartCode	    varchar(10)	            รหัสแผนก
CreditDay	    int	                    เครดิตของลูกค้า
DueDate	            datetime	            วันที่ครบกำหนดเครดิต
SaleCode	    varchar(20)	            รหัสพนักงานขาย
SaleName	    varchar(255)	    ชื่อพนักงานขาย
TaxRate	            money	            อัตราภาษี 7%
IsConfirm	    int	                    สถานะอนุมัติ 0= ไม่ได้ถูกอนุมัติหรืออ้างอิง 1=ถูกอนุมัติหรืออ้างอิงไปแล้ว
MyDescription	    varchar(255)	    หมายเหตุของเอกสาร
BeforeTaxAmount	    money	            มูลค่าก่อนภาษี
TaxAmount	    money	            มูลภาษี
TotalAmount	    money	            มูลค่าทั้งหมด
SumOfWTax	    money	            ยอดภาษีหัก ณ ที่จ่าย
NetAmount	    money	            มูลค่าสุทธิ
BillBalance	    money	            ยอดคงเหลือตัดมัดจำ
OtherIncome	    money	            รายได้อื่นๆ เพื่อให้ลงบัญชีได้
OtherExpense	    money	            ค่าใช้จ่ายอื่นๆ
ExcessAmount1	    money	            เงินเกินใบเสร็จรับ
ExcessAmount2	    money	            ยอดเงินเกินที่พัดไว้นำมาหักในใบเสร็จ
ChargeAmount	    money	            ยอด Charge บัตรเครดิต
ChangeAmount	    money	            ยอดเงินทอน
RefNo	            money	            อ้างอิงเอกสารใบสั่งขาย/สั่งจอง
CurrencyCode	    money	            รหัสสกุลเงิน
ExchangeRate	    money	            อัตราแลกเปลี่ยนเงินตรา
SumCashAmount	    money	            ยอดเงินสดรับ
SumChqAmount	    money	            ยอดเช็ครับ
SumCreditAmount     money	            ยอดบัตรเครดิต
SumBankAmount 	    money	            ยอดเงินโอน
GLFormat	    varchar(5)	            รูปแบบการเชื่อม GL
GLStartPosting	    int	
IsPostGL	    int	                    0= ยังไม่ผ่านรายการ 1= ผ่านรายการแล้ว
IsCancel	    int	                    0= ยังไม่ยกเลิก 1= ยกเลิก
IsReturnMoney	    int	                    สถานะการนำไปลดหนี้คืนเงินมัดจำ
AllocateCode	    varchar(10)	            รหัสการจัดสรร
ProjectCode	    varchar(10)	            รหัสโครงการ
BillGroup	    varchar(10)	            กลุ่มของบิล/ภาษี
RecurName	    varchar(40)	            บันทึกเป็น Recur
ConfirmCode	    varchar(10)	            รหัสผู้อนุมัติ
ConfirmDateTime	    datetime	            วันเวลาอนุมัติ
CancelCode	    varchar(10)	            รหัสผู้ยกเลิกเอกสาร
CancelDateTime	    datetime	            วันเวลายกเลิกเอกสาร
CreatorCode	    varchar(10)	            รหัสผู้สร้างเอกสาร
CreateDateTime	    datetime	            วันเวลาสร้างเอกสาร
LastEditorCode	    varchar(10)	            รหัสผู้แก้ไขเอกสารล่าสุด
LastEditDateT	    datetime	            วันเวลาแก้ไขเอกสารล่าสุด
```		
## 2.BCOutPutTax	    ตารางภาษีขาย	
SaveFrom	    int	                    บันทึกข้อมูลจาก 0=เงินมัดจำจ่าย 1=ซื้อสินค้า 2=ส่งคืนสินค้า 3=เพิ่มหนี้ 4=จ่ายชำระหนี้ 5=จ่ายเงินอื่นๆ 6=GL
DocNo	            varchar(20)	            เลขที่เอกสาร
BookCode	        varchar(15)	            รหัสสมุดรายวัน
Source	            int	                    ที่มาตอนที่โอน(มาจากระบบไหน) กำหนดไว้ให้มีค่า 6
DocDate	            datetime	            วันที่เอกสาร
TaxDate	            datetime	            วันที่ภาษี
TaxNo	            varchar(20)	            เลขที่ภาษี
ArCode	            varchar(20)	            รหัสลูกค้า
ShortTaxDesc	    varchar(100)	        คำอธิบายภาษี = ขายสินค้า
TaxRate	            money	                อัตราภาษีมูลค่าเพิ่ม
Process	            int	                    เพิ่มหรือลดภาษี กำหนดให้มีค่า 1
BeforeTaxAmount	    money	                จำนวนเงินก่อนภาษี
TaxAmount	        money	                ภาษีมูลค่าเพิ่ม
TAXID	            varchar(20)	            เลขประจำตัวผู้เสียภาษีของลูกค้า
CreatorCode	        varchar(20)	            รหัสผู้สร้างเอกสาร
CreateDateTime	    datetime	            วันเวลาสร้างเอกสาร


**API**

**ค้นหาใบมัดจำตามเลขที่เอกสาร**

GET : http://localhost:8000/ardeposit?docno=DR6011-0002

**Response**

{
    "status": "success",
    "data": {
        "row_order": 60,
        "doc_no": "DR6011-0002",
        "doc_date": "2017-11-22T00:00:00Z",
        "tax_type": 1,
        "tax_no": "DR6011-0002",
        "tax_date": "2017-11-22T00:00:00Z",
        "book_code": "03",
        "tax_id": "",
        "ar_code": "AR-03799",
        "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
        "sale_code": "03",
        "sale_name": "สุจิตรา จันทร์พงษ์",
        "depart_code": "SALE",
        "credit_day": 0,
        "due_date": "2017-11-22T00:00:00Z",
        "tax_rate": 7,
        "is_confirm": 0,
        "my_description": "รับเงินมัดจำสินค้าสั่งผลิต ชุดคานพร้อมชุดรัดแบบ ยอดรวม907,850บาท ค้างชำระ405,850บาท",
        "before_tax_amount": 186915.89,
        "tax_amount": 13084.11,
        "total_amount": 200000,
        "sum_of_w_tax": 0,
        "net_amount": 200000,
        "bill_balance": 200000,
        "other_income": 0,
        "other_expense": 0,
        "excess_amount_1": 0,
        "excess_amount_2": 0,
        "charge_amount": 0,
        "change_amount": 0,
        "ref_no": "",
        "currency_code": "",
        "exchange_rate": 1,
        "sum_cash_amount": 0,
        "sum_chq_amount": 0,
        "sum_credit_amount": 0,
        "sum_bank_amount": 200000,
        "gl_format": "D01",
        "gl_start_posting": 0,
        "is_post_gl": 0,
        "is_cancel": 0,
        "is_return_money": 0,
        "allocate_code": "",
        "project_code": "",
        "bill_group": "",
        "recur_name": "",
        "confirm_code": "",
        "confirm_date_time": "",
        "cancel_code": "",
        "cancel_date_time": "",
        "creator_code": "kae",
        "create_date_time": "2017-11-22T10:21:31Z",
        "last_editor_code": "",
        "last_edit_date_t": ""
    }
}


**ค้นหา เอกสารใบรับเงินมัดจำ ตาคำค้นหา**

GET : http://localhost:8001/ardeposits?keyword=D


**Reponse** 

{
    "status": "success",
    "data": [
        {
            "row_order": 52,
            "doc_no": "DR6004-0001",
            "doc_date": "2017-04-26T00:00:00Z",
            "tax_type": 1,
            "tax_no": "DR6004-0001",
            "tax_date": "2017-04-26T00:00:00Z",
            "book_code": "03",
            "tax_id": "",
            "ar_code": "AR-03799",
            "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "depart_code": "",
            "credit_day": 0,
            "due_date": "2017-04-28T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "เงินมัดจำค่าสินค้า",
            "before_tax_amount": 46728.97,
            "tax_amount": 3271.03,
            "total_amount": 50000,
            "sum_of_w_tax": 0,
            "net_amount": 50000,
            "bill_balance": 50000,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 50000,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "jaja2525",
            "create_date_time": "2017-04-28T15:02:41Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        },
        {
            "row_order": 54,
            "doc_no": "DR6004-0002",
            "doc_date": "2017-04-29T00:00:00Z",
            "tax_type": 1,
            "tax_no": "DR6004-0002",
            "tax_date": "2017-04-29T00:00:00Z",
            "book_code": "03",
            "tax_id": "",
            "ar_code": "AR-03802",
            "ar_name": "นายธนิกร  กาจันตา",
            "sale_code": "02",
            "sale_name": "นพดล กันทา",
            "depart_code": "",
            "credit_day": 0,
            "due_date": "2017-04-29T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "รับมัดจำค่าซื้อแบบเหล็กขนาด 10 x 1.20 ม. จำนวน 20 แผ่น",
            "before_tax_amount": 2056.07,
            "tax_amount": 143.93,
            "total_amount": 2200,
            "sum_of_w_tax": 0,
            "net_amount": 2200,
            "bill_balance": 0,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 2200,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "sale",
            "create_date_time": "2017-04-29T15:05:45Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        },
        {
            "row_order": 55,
            "doc_no": "DR6004-0003",
            "doc_date": "2017-04-29T00:00:00Z",
            "tax_type": 1,
            "tax_no": "DR6004-0003",
            "tax_date": "2017-04-29T00:00:00Z",
            "book_code": "03",
            "tax_id": "",
            "ar_code": "AR-03799",
            "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "depart_code": "",
            "credit_day": 0,
            "due_date": "2017-05-02T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "",
            "before_tax_amount": 88650.47,
            "tax_amount": 6205.53,
            "total_amount": 94856,
            "sum_of_w_tax": 0,
            "net_amount": 94856,
            "bill_balance": 94856,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 94856,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "tawon",
            "create_date_time": "2017-05-02T08:51:50Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        },
        {
            "row_order": 59,
            "doc_no": "DR6011-0001",
            "doc_date": "2017-11-07T00:00:00Z",
            "tax_type": 1,
            "tax_no": "DR6011-0001",
            "tax_date": "2017-11-07T00:00:00Z",
            "book_code": "03",
            "tax_id": "",
            "ar_code": "AR-03799",
            "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
            "sale_code": "02",
            "sale_name": "นพดล กันทา",
            "depart_code": "SALE",
            "credit_day": 0,
            "due_date": "2017-11-07T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "รับเงินมัดจำค่าสั่งซื้อสินค้า 1.ชุดยกบล็อกคอนกรีต 2 ชุด 2.ชุดแบบพิเศษบ้านน็อคดาวน์ 4 ชุด ค้างชำระ103,850บาท",
            "before_tax_amount": 280373.83,
            "tax_amount": 19626.17,
            "total_amount": 300000,
            "sum_of_w_tax": 0,
            "net_amount": 300000,
            "bill_balance": 300000,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 300000,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "kae",
            "create_date_time": "2017-11-07T09:17:11Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        },
        {
            "row_order": 60,
            "doc_no": "DR6011-0002",
            "doc_date": "2017-11-22T00:00:00Z",
            "tax_type": 1,
            "tax_no": "DR6011-0002",
            "tax_date": "2017-11-22T00:00:00Z",
            "book_code": "03",
            "tax_id": "",
            "ar_code": "AR-03799",
            "ar_name": "บริษัท เอ็กเซคคิวทีฟ เรสซิเดนซ์ ดีเวลลอปเม้นท์ จำกัด (สำนักงานใหญ่)",
            "sale_code": "03",
            "sale_name": "สุจิตรา จันทร์พงษ์",
            "depart_code": "SALE",
            "credit_day": 0,
            "due_date": "2017-11-22T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "รับเงินมัดจำสินค้าสั่งผลิต ชุดคานพร้อมชุดรัดแบบ ยอดรวม907,850บาท ค้างชำระ405,850บาท",
            "before_tax_amount": 186915.89,
            "tax_amount": 13084.11,
            "total_amount": 200000,
            "sum_of_w_tax": 0,
            "net_amount": 200000,
            "bill_balance": 200000,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 0,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 200000,
            "gl_format": "D01",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "kae",
            "create_date_time": "2017-11-22T10:21:31Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        },
        {
            "row_order": 77,
            "doc_no": "S01-DP6102-0001",
            "doc_date": "2018-02-13T00:00:00Z",
            "tax_type": 1,
            "tax_no": "S01-DP6102-0001",
            "tax_date": "2018-02-13T00:00:00Z",
            "book_code": "6",
            "tax_id": "5557231229",
            "ar_code": "45040",
            "ar_name": "",
            "sale_code": "56163",
            "sale_name": "",
            "depart_code": "",
            "credit_day": 1,
            "due_date": "2018-02-13T00:00:00Z",
            "tax_rate": 7,
            "is_confirm": 0,
            "my_description": "Test",
            "before_tax_amount": 93,
            "tax_amount": 7,
            "total_amount": 100,
            "sum_of_w_tax": 0,
            "net_amount": 100,
            "bill_balance": 100,
            "other_income": 0,
            "other_expense": 0,
            "excess_amount_1": 0,
            "excess_amount_2": 0,
            "charge_amount": 0,
            "change_amount": 0,
            "ref_no": "Ref",
            "currency_code": "",
            "exchange_rate": 1,
            "sum_cash_amount": 100,
            "sum_chq_amount": 0,
            "sum_credit_amount": 0,
            "sum_bank_amount": 0,
            "gl_format": "",
            "gl_start_posting": 0,
            "is_post_gl": 0,
            "is_cancel": 0,
            "is_return_money": 0,
            "allocate_code": "",
            "project_code": "",
            "bill_group": "",
            "recur_name": "",
            "confirm_code": "",
            "confirm_date_time": "",
            "cancel_code": "",
            "cancel_date_time": "",
            "creator_code": "moo",
            "create_date_time": "2018-02-13T16:18:19.053Z",
            "last_editor_code": "",
            "last_edit_date_t": ""
        }
    ]
}

**บันทึก ใบรับเงินมัดจำ**

POST : http://localhost:8000/ardeposit

payload = {
	"doc_no":"S01-DP6102-0001",
	"doc_date":"2018/02/13",
	"tax_date":"2018/02/13",
	"tax_type":1,
	"tax_no":"S01-DP6102-0001",
	"book_code":"6",
	"tax_id":"5557231229",
	"ar_code":"45040",
	"ar_name":"",
	"depart_code":"",
	"credit_day":1,
	"due_date":"2018/02/13",
	"sale_code":"56163",
	"sale_name":"",
	"tax_rate":7,
	"is_confirm":0,
	"my_description":"",
	"before_tax_amount":93,
	"tax_amount":7,
	"total_amount":100,
	"sum_of_w_tax":0,
	"net_amount":100,
	"bill_balance":100,
	"other_income":0,
	"other_expense":0,
	"ref_no":"Ref",
	"exchange_rate":1.0,
	"sum_cash_amount":100,
	"creator_code":"moo"
}



**เปลี่ยนแปลง ใบรับเงินมัดจำ**

PUT : http://localhost:8000/ardeposit

payload = {
	"doc_no":"S01-DP6102-0001",
	"doc_date":"2018/02/13",
	"tax_date":"2018/02/13",
	"tax_type":1,
	"tax_no":"S01-DP6102-0001",
	"book_code":"6",
	"tax_id":"5557231229",
	"ar_code":"45040",
	"ar_name":"",
	"depart_code":"",
	"credit_day":1,
	"due_date":"2018/02/13",
	"sale_code":"56163",
	"sale_name":"",
	"tax_rate":7,
	"is_confirm":0,
	"my_description":"",
	"before_tax_amount":93,
	"tax_amount":7,
	"total_amount":100,
	"sum_of_w_tax":0,
	"net_amount":100,
	"bill_balance":100,
	"other_income":0,
	"other_expense":0,
	"ref_no":"Ref",
	"exchange_rate":1.0,
	"sum_cash_amount":100,
	"creator_code":"moo"
}
