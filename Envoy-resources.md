# Introduction
Hi!

I'm reverse engineering my Envoy-S, since they appear to be undocumented and I want access to it. All resources here are unauthenticated

# Resources on `/`
All "resources" are constructed from running something along the lines of: `curl -s http://192.168.1.117/<resource>`.

## Resource: `/production.json?details=1`

```go
type Production struct {
	Production []struct {
		Type             string  `json:"type"`
		ActiveCount      int     `json:"activeCount"`
		ReadingTime      int     `json:"readingTime"`
		WNow             int     `json:"wNow"`
		WhLifetime       int     `json:"whLifetime"`
		MeasurementType  string  `json:"measurementType,omitempty"`
		VarhLeadLifetime int     `json:"varhLeadLifetime,omitempty"`
		VarhLagLifetime  float64 `json:"varhLagLifetime,omitempty"`
		VahLifetime      float64 `json:"vahLifetime,omitempty"`
		RmsCurrent       float64 `json:"rmsCurrent,omitempty"`
		RmsVoltage       float64 `json:"rmsVoltage,omitempty"`
		ReactPwr         float64 `json:"reactPwr,omitempty"`
		ApprntPwr        float64 `json:"apprntPwr,omitempty"`
		PwrFactor        int     `json:"pwrFactor,omitempty"`
		WhToday          int     `json:"whToday,omitempty"`
		WhLastSevenDays  int     `json:"whLastSevenDays,omitempty"`
		VahToday         float64 `json:"vahToday,omitempty"`
		VarhLeadToday    int     `json:"varhLeadToday,omitempty"`
		VarhLagToday     float64 `json:"varhLagToday,omitempty"`
		Lines            []struct {
			WNow             float64 `json:"wNow"`
			WhLifetime       int     `json:"whLifetime"`
			VarhLeadLifetime int     `json:"varhLeadLifetime"`
			VarhLagLifetime  float64 `json:"varhLagLifetime"`
			VahLifetime      float64 `json:"vahLifetime"`
			RmsCurrent       float64 `json:"rmsCurrent"`
			RmsVoltage       float64 `json:"rmsVoltage"`
			ReactPwr         float64 `json:"reactPwr"`
			ApprntPwr        float64 `json:"apprntPwr"`
			PwrFactor        int     `json:"pwrFactor"`
			WhToday          int     `json:"whToday"`
			WhLastSevenDays  int     `json:"whLastSevenDays"`
			VahToday         float64 `json:"vahToday"`
			VarhLeadToday    int     `json:"varhLeadToday"`
			VarhLagToday     float64 `json:"varhLagToday"`
		} `json:"lines,omitempty"`
	} `json:"production"`
	Consumption []struct {
		Type             string  `json:"type"`
		ActiveCount      int     `json:"activeCount"`
		MeasurementType  string  `json:"measurementType"`
		ReadingTime      int     `json:"readingTime"`
		WNow             float64 `json:"wNow"`
		WhLifetime       int     `json:"whLifetime"`
		VarhLeadLifetime int     `json:"varhLeadLifetime"`
		VarhLagLifetime  float64 `json:"varhLagLifetime"`
		VahLifetime      int     `json:"vahLifetime"`
		RmsCurrent       float64 `json:"rmsCurrent"`
		RmsVoltage       float64 `json:"rmsVoltage"`
		ReactPwr         float64 `json:"reactPwr"`
		ApprntPwr        float64 `json:"apprntPwr"`
		PwrFactor        float64 `json:"pwrFactor"`
		WhToday          int     `json:"whToday"`
		WhLastSevenDays  int     `json:"whLastSevenDays"`
		VahToday         int     `json:"vahToday"`
		VarhLeadToday    int     `json:"varhLeadToday"`
		VarhLagToday     float64 `json:"varhLagToday"`
		Lines            []struct {
			WNow             float64 `json:"wNow"`
			WhLifetime       int     `json:"whLifetime"`
			VarhLeadLifetime int     `json:"varhLeadLifetime"`
			VarhLagLifetime  float64 `json:"varhLagLifetime"`
			VahLifetime      int     `json:"vahLifetime"`
			RmsCurrent       float64 `json:"rmsCurrent"`
			RmsVoltage       float64 `json:"rmsVoltage"`
			ReactPwr         float64 `json:"reactPwr"`
			ApprntPwr        float64 `json:"apprntPwr"`
			PwrFactor        float64 `json:"pwrFactor"`
			WhToday          int     `json:"whToday"`
			WhLastSevenDays  int     `json:"whLastSevenDays"`
			VahToday         int     `json:"vahToday"`
			VarhLeadToday    int     `json:"varhLeadToday"`
			VarhLagToday     int     `json:"varhLagToday"`
		} `json:"lines"`
	} `json:"consumption"`
	Storage []struct {
		Type        string `json:"type"`
		ActiveCount int    `json:"activeCount"`
		ReadingTime int    `json:"readingTime"`
		WNow        int    `json:"wNow"`
		WhNow       int    `json:"whNow"`
		State       string `json:"state"`
	} `json:"storage"`
}
```

## Resource: /inventory.json
```go
type Inventory []struct {
	Type    string `json:"type"`
	Devices []struct {
		PartNum        string   `json:"part_num"`
		Installed      string   `json:"installed"`
		SerialNum      string   `json:"serial_num"`
		DeviceStatus   []string `json:"device_status"`
		LastRptDate    string   `json:"last_rpt_date"`
		AdminState     int      `json:"admin_state"`
		DevType        int      `json:"dev_type"`
		CreatedDate    string   `json:"created_date"`
		ImgLoadDate    string   `json:"img_load_date"`
		ImgPnumRunning string   `json:"img_pnum_running"`
		Ptpn           string   `json:"ptpn"`
		Chaneid        int      `json:"chaneid"`
		DeviceControl  []struct {
			Gficlearset bool `json:"gficlearset"`
		} `json:"device_control"`
		Producing     bool `json:"producing"`
		Communicating bool `json:"communicating"`
		Provisioned   bool `json:"provisioned"`
		Operating     bool `json:"operating"`
	} `json:"devices"`
}
```

# Resources on: /ivp
## /ivp/meters
```go
type Meters []struct {
	Eid             int           `json:"eid"`
	State           string        `json:"state"`
	MeasurementType string        `json:"measurementType"`
	PhaseMode       string        `json:"phaseMode"`
	PhaseCount      int           `json:"phaseCount"`
	MeteringStatus  string        `json:"meteringStatus"`
	StatusFlags     []interface{} `json:"statusFlags"`
}
```
## /ivp/peb/reportsettings
```go
type ReportSettings struct {
	Reportsettings struct {
		Bandwidth         string `json:"bandwidth"`
		DiagDurationMins  int    `json:"diag_duration_mins"`
		DiagRemainingSecs int    `json:"diag_remaining_secs"`
	} `json:"reportsettings"`
}
```
# Resources on: api/v1/production
## /api/v1/production/inverters
```go
type ProductionInverters []struct {
	SerialNumber    string `json:"serialNumber"`
	LastReportDate  int    `json:"lastReportDate"`
	DevType         int    `json:"devType"`
	LastReportWatts int    `json:"lastReportWatts"`
	MaxReportWatts  int    `json:"maxReportWatts"`
}
```

# Resources on: /installer
## /installer/agf/inverters_status.json
```go
type InverterStatus []struct {
	SerialNum        string `json:"serial_num"`
	DeviceType       string `json:"device_type"`
	DeviceRecordType string `json:"device_record_type"`
	AdminState       int    `json:"admin_state"`
	PhInd            string `json:"ph_ind"`
	GcpaPhInd        string `json:"gcpa_ph_ind"`
	ManPhInd         string `json:"man_ph_ind"`
	Status           int    `json:"status"`
	Message          string `json:"message"`
}
```
## /installer/pcu_comm_check
```go
type map[string]int // (Ab)uses the root dictionary for <PCU serial number>:<check status> e.g.: {"1245": 5, "1236": 5, ...}
                    // Also includes the serial number for the NSRB in the same structure
```

# Resources on /admin/
## /admin/lib/wireless_display.json?site_info=1