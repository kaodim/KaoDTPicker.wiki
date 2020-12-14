Here's an example of basic usage:

```javascript
import React,from 'react';
import Kaolendar from 'kao-dtpicker'

function MyApp() {
  // ...
  return (
    <div>
      <Kaolendar
        calendarMonths={calendarMonths}
        dpBannerRebateText='Rebate indication message'
        dpBannerSurchargeText='Surcharge indication message'
        dpBannerText='General message'
        hasTimePicker
        metaSurchargable={metaCalendarMonths.surchargable}
        metaRebatable={metaCalendarMonths.rebatable}
        metaTimeRebatable={metaCalTimeslots.rebatable}
        metaTimeSurchargable={metaCalTimeslots.surchargable}
        timeslots={calTimeslots}
      />
    </div>
  )
}
```
### Props
#### Kaolendar
Display Kaodim custom date time picker.

|Prop name|Description|Default value|
|------------------|-----------|-----------|
|calendarMonths|Months of the calendar. Used to render months and days|`[]`|
|disableBannerIcon|Disable dynamic price type(surcharge/rebate) icons in banner|`false`|
|dpBannerRebateText|Rebate banner message text when there is rebate amount|`''`|
|dpBannerRebateText|Surcharge banner message text when there is surcharge amount|`''`|
|dpBannerText|General banner message text (for Vendor)|`''`|
|hasTimePicker|Show timeslots picker|`false`|
|metaRebatable|Month rebatable from meta data|`false`|
|metaSurchargable|Month surchargable from meta data|`false`|
|metaTimeRebatable|Time rebatable from meta data|`false`|
|metaTimeSurchargable|Timek surchargable from meta data|`false`|
|onChange|Function called when user selects date/time|`() => {}`|
|rebateGif|Custom rebate gif icon|`''`|
|surchargeGif|Custom rebate gif icon|`''`|
|timeslots|Timeslots of certain day. Used to render timeslots of the day|`[]`|
|totalPrice|Total price of pre-selected date/time|`0`|
|value|Pre-selected date|`''`|




<!-- 
Kaolendar.defaultProps = {
  calendarMonths: [],
  disableBannerIcon: false,
  dpBannerRebateText: '',
  dpBannerSurchargeText: '',
  dpBannerText: '',
  hasTimePicker: false,
  metaRebatable: false,
  metaSurchargable: false,
  metaTimeRebatable: false,
  metaTimeSurchargable: false,
  onChange: () => {},
  rebateGif: '',
  surchargeGif: '',
  timeslots: [],
  totalPrice: 0,
  totalSurchargeAmountText: '',
  value: ''
}

Kaolendar.propTypes = {
  calendarMonths: PropTypes.array,
  disableBannerIcon: PropTypes.bool,
  dpBannerRebateText: PropTypes.string,
  dpBannerSurchargeText: PropTypes.string,
  dpBannerText: PropTypes.string,
  hasTimePicker: PropTypes.bool,
  metaRebatable: PropTypes.bool,
  metaSurchargable: PropTypes.bool,
  metaTimeRebatable: PropTypes.bool,
  metaTimeSurchargable: PropTypes.bool,
  onChange: PropTypes.func,
  rebateGif: PropTypes.string,
  surchargeGif: PropTypes.string,
  timeslots: PropTypes.array,
  totalPrice: PropTypes.number,
  totalSurchargeAmountText: PropTypes.string,
  value: PropTypes.string
} -->