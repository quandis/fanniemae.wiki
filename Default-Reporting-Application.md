# Overview

Attorneys may integrate with Fannie Mae's Default Reporting Application (DRA) system via:

- Web UI drag-and-drop
- sFTP delivery
- Web UI data entry

# Endpoints

|Environment|Purpose|URI|
|-|-|-|
|UAT|User acceptance and systems integration testing.|[uatfannie.quandis.io](https://uatfannie.quandis.io)|
|PROD|Production environment|[fannie.quandis.io](https://fannie.quandis.io)|
|sFTP|Both UAT and PROD sFTP file delivery.|sftpfannie.quandis.io|

# Getting a user account

> For UAT access, please contact [fannie.support@quandis.com](mailto:fannie.support@quandis.com).

If your organization already has a P360 account with Fannie Mae, you should be able to use the same credentials for DRA.  
If you do not have an existing P360 account, contact the [DRA team](mailto:dra_support@fanniemae.com) at Fannie Mae to have an account provisioned. User names based on email addresses are recommended (e.g. `jane.doe@mylawfirm.com`). If the user account will be used via automation, an account like `uat.integration@lawfirm.com` is recommended.

# Drag-and-drop Uploads

The DRA system is configured to support the former DMRS data files. To upload such files via the web site:

- Login into the DRA site
- Navigate to Landing Pages > Default Reporting
- Click in the Import File tab
- Drag and drop an Events file onto the area that says 'Drag and Drop DR Legacy Events'

![image](https://user-images.githubusercontent.com/1129020/158607469-31f0c0cb-7c2c-46d6-b26c-4528980f3fed.png)

Once a file is dropped, it will be queued for import. Imports may take a few minutes to execute, but should generally complete within a few minutes.  Once complete, you can see detailed results by clicking on the Import File hyperlink in the detail panel.

# sFTP Uploads

To deliver data to DRA via sFTP, you must:

- Get a user account, and
- Contact [fannie.support@quandis.com](mailto:fannie.support@quandis.com) to initiate the following steps:
  - a UAT account similar to `uat.integrations@somelawfirm.com` will be created on the sFTP server
  - a PROD account similar to `integrations@somelawfirm.com` will be created on the sFTP server 
  - for each account, a 2048-bit SSH key pair must be generated
    - your IT team should create the SSH key pair, and provide DRA with the SSH public key
    - your IT team should use the SSH private key to authenticate
    - if needed, Quandis can create the SSH key pair for you, but you must keep the private key secure. 
Quandis' security policies prohibit retaining private keys generated on your behalf.

> The sFTP site server is an [AWS Transfer server](https://aws.amazon.com/aws-transfer-family/). It accepts connections via port 22, and requires an SSH key to connect.

Once you've established an sFTP account, you may upload the same DR Legacy Events files to the sFTP site. DR Legacy events files must:

- be an Excel `xlsx` spreadsheet, or delimited text file
- include the name `Events`

Allowed file name would include:

- events.xlsx
- mylawfirm.events.xlsx
- mylawfirm.events.2022-04-01.csv

Invalid file names would include:

- mylawfirm.xlsx (no 'Events' in the file name)
- mylawfirm.events.xls (not an Excel .xlsx format)

The DRA system will monitor for such files, and automatically queue them for import, removing them from the sFTP site once they have been queued for import.

# API Integration

Bulk operations are supported via API calls. To establish credentials for API calls:

- Contact Fannie Mae to have a user account provisioned (such as uat.integration@somelawfirm.com)
- See QBO's [Authentication](https://github.com/quandis/qbo3-Documentation/wiki/api-overview#authentication) documentation

Once you have credentials, you can POST data to trigger QBO import routines. 

## DR Legacy Event Imports

To import data structured for Fannie Mae's older DMRS system, the endpoint is:

`/api/import/legacyevents`

To submit data to this endpoint, you will need to specify a filename ending with `.csv` or `.xlsx`, along with matching content.

## DR Legacy Events CSV Submission

Pattern:

```xml
POST https://uatfannie.quandis.io/api/import/legacyevents?PreTransform_FileName={FileName}
Content-type: text/plain; charset=UTF-8

EVENT,P001749,E0130,Foreclosure Referral Package received by Attorney,SS00005,P002886,Nationstar Mortgage LLC,660790361,2022-01-18T10:34:54,2022-01-18T10:34:54,2022-01-18T10:34:54,FA52853117,FIRMWARE,,,,,P000001,Fannie Mae,1665557617,,,,,,,,,,FL,,,,,,,,,,,,,,,,,,,,,,,P001749,22-003316,Judicial,Unknown,,,,,,,,,,,,Active,,,,,, ,, ,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,"Acme and Sons, PLLC"
```

> The full DMRS file format is supported, but the `HEADER` and `FOOTER` rows are now optional. This example skips those rows for brevity.


## DR Legacy Events XML Submission

Pattern:

```xml
POST https://uatfannie.quandis.io/api/import/legacyevents?PreTransform_FileName={FileName}
Content-type: text/plain; charset=UTF-8

<Content>
    <Body>
        <RecordType>EVENT</RecordType>
        <ProviderCode>P000044</ProviderCode>
        <BusinessEventCode>E0290</BusinessEventCode>
        <BusinessEventName/>
        <SourceSystemCode>SS00005</SourceSystemCode>
        <ServicerCode>P002886</ServicerCode>
        <ServicerName>ServicerName</ServicerName>
        <ServicerLoanNumberID>0659442065</ServicerLoanNumberID>
        <EventActualDate>2022-03-07T00:00:00</EventActualDate>
        <EventCreatedDate>2022-03-07T00:00:00</EventCreatedDate>
        <EventRecordedDate>2022-03-07T00:00:00</EventRecordedDate>
        <EventProcessID/>
        <ProcessorID>99999</ProcessorID>
        <ProcessorName>ProcessorName</ProcessorName>
        <DelayTypeCode/>
        <SubservicerCode/>
        <SubservicerName>SubservicerName</SubservicerName>
        <InvestorCode>P000001</InvestorCode>
        <InvestorName>Fannie Mae</InvestorName>
        <InvestorLoanNumberID/>
        <InvestorServicerID/>
        <DelayActualStartDate/>
        <DelayProjectedEndDate/>
        <DelayEndReasonCode/>
        <DelayDetails/>
        <PrimaryBorrowerLastName/>
        <PrimaryBorrowerFirstName/>
        <SecondaryBorrowerLastName/>
        <SecondaryBorrowerFirstName/>
        <PropertyAddressANSIStateCode>LA</PropertyAddressANSIStateCode>
        <PropertyCountyANSICode/>
        <PropertyCountryISOCode/>
        <PropertyPrimaryResidenceIndicator/>
        <DwellingResidenceType/>
        <OriginalMortgageAmount/>
        <UnpaidPrincipalBalanceAmount/>
        <OldestUnpaidInstallmentDate/>
        <LoanOriginationClosingDate/>
        <LitigationIndicator/>
        <LienPriorityType/>
        <MortgageType/>
        <MortgageFinanceType/>
        <LoanMilitaryProtectionStatusIndicator/>
        <ServicingPortfolioPoolCertID/>
        <ServicingPortfolioPoolCertIssueDate/>
        <FICOScoreVL/>
        <GuarantorCode/>
        <GuarantorLoanNumberID/>
        <MIInsurerCode/>
        <MIPayerType/>
        <InsurerMICertID/>
        <InsurerMICertDate>1900-01-01</InsurerMICertDate>
        <AssignedFCAttorneyCode>P000044</AssignedFCAttorneyCode>
        <FCAttorneyFileID>19-1209</FCAttorneyFileID>
        <FCMethodType>Judicial</FCMethodType>
        <PropertyCurrentOccupancyType/>
        <FCSaleResultType/>
        <FCSaleScheduledDate/>
        <FCSaleRescissionReasonCode/>
        <LegalProcessServiceMethodType/>
        <FCJudgmentType/>
        <PursueDeficiencyIndicator/>
        <RestartIndicator/>
        <FCSaleChangedReasonCode/>
        <PreSaleBorrowerRightToCureEndDate/>
        <JudgmentAmount/>
        <InStateServiceIndicator>1</InStateServiceIndicator>
        <FCStatusType/>
        <FCFileClosedReasonType/>
        <FCSaleBidAmount/>
        <PropertyInspectionTypeCode/>
        <RedemptionPeriodProjectedEndDate/>
        <FinalLawDate/>
        <BKStatusIndicator>1</BKStatusIndicator>
        <AssignedBKAttorneyCode>P000044</AssignedBKAttorneyCode>
        <BKBorrowerIntentToSurrenderPropertyIndicator/>
        <BKCaseNumberID>16-10899</BKCaseNumberID>
        <BKChapterTypeCode>Chapter13</BKChapterTypeCode>
        <BKDistrictCode/>
        <BKDistrictName>BKDistrictName</BKDistrictName>
        <BKFilerType/>
        <BKFilingDate/>
        <BKFilingLastPaidInstallmentDate/>
        <BKFilingANSIStateCode>LA</BKFilingANSIStateCode>
        <BKPostPetitionPlanDate/>
        <BKReferralType>NotListed</BKReferralType>
        <BKPlanAmendedType/>
        <BKPOCBarDate/>
        <BKPostPetitionPaymentAmount/>
        <BKPostPetitionPaymentDueDate/>
        <PropertyValuationMethodType/>
        <PropertyValuationAmount/>
        <PropertyValuationDate/>
        <PaymentChangeNoticeReasonType/>
        <MFRRequestedReasonType/>
        <FilingDispositionType/>
        <TrusteePayAllIndicator/>
        <CramDownIndicator/>
        <CramDownAmount/>
        <PropertyValueAsAssetIndicator/>
        <PropertySalePriceAmount/>
        <LoanDelinquencyEventType/>
        <ServicingTransferorCode/>
        <ServicingTransferorName/>
        <ServicingTransfereeCode/>
        <ServicingTransfereeName/>
        <PropertyCountyANSIName/>
        <AssignedFCAttorneyName>Acme Law</AssignedFCAttorneyName>
        <AssignedBKAttorneyName>Acme Law</AssignedBKAttorneyName>
        <DocumentTypeCode/>
    </Body>
    <Body>
        <RecordType>EVENT</RecordType>
        <ProviderCode>P000044</ProviderCode>
        <BusinessEventCode>E0290</BusinessEventCode>
        <BusinessEventName/>
        <SourceSystemCode>SS00005</SourceSystemCode>
        <ServicerCode>P002886</ServicerCode>
        <ServicerName>ServicerName</ServicerName>
        <ServicerLoanNumberID>0630173250</ServicerLoanNumberID>
        <EventActualDate>2022-03-07T00:00:00</EventActualDate>
        <EventCreatedDate>2022-03-07T00:00:00</EventCreatedDate>
        <EventRecordedDate>2022-03-07T00:00:00</EventRecordedDate>
        <EventProcessID/>
        <ProcessorID>99999</ProcessorID>
        <ProcessorName>ProcessorName</ProcessorName>
        <DelayTypeCode/>
        <SubservicerCode/>
        <SubservicerName>SubservicerName</SubservicerName>
        <InvestorCode>P000001</InvestorCode>
        <InvestorName>Fannie Mae</InvestorName>
        <InvestorLoanNumberID/>
        <InvestorServicerID/>
        <DelayActualStartDate/>
        <DelayProjectedEndDate/>
        <DelayEndReasonCode/>
        <DelayDetails/>
        <PrimaryBorrowerLastName/>
        <PrimaryBorrowerFirstName/>
        <SecondaryBorrowerLastName/>
        <SecondaryBorrowerFirstName/>
        <PropertyAddressANSIStateCode>LA</PropertyAddressANSIStateCode>
        <PropertyCountyANSICode/>
        <PropertyCountryISOCode/>
        <PropertyPrimaryResidenceIndicator/>
        <DwellingResidenceType/>
        <OriginalMortgageAmount/>
        <UnpaidPrincipalBalanceAmount/>
        <OldestUnpaidInstallmentDate/>
        <LoanOriginationClosingDate/>
        <LitigationIndicator/>
        <LienPriorityType/>
        <MortgageType/>
        <MortgageFinanceType/>
        <LoanMilitaryProtectionStatusIndicator/>
        <ServicingPortfolioPoolCertID/>
        <ServicingPortfolioPoolCertIssueDate/>
        <FICOScoreVL/>
        <GuarantorCode/>
        <GuarantorLoanNumberID/>
        <MIInsurerCode/>
        <MIPayerType/>
        <InsurerMICertID/>
        <InsurerMICertDate>1900-01-01</InsurerMICertDate>
        <AssignedFCAttorneyCode>P000044</AssignedFCAttorneyCode>
        <FCAttorneyFileID>20-0352</FCAttorneyFileID>
        <FCMethodType>Judicial</FCMethodType>
        <PropertyCurrentOccupancyType/>
        <FCSaleResultType/>
        <FCSaleScheduledDate/>
        <FCSaleRescissionReasonCode/>
        <LegalProcessServiceMethodType/>
        <FCJudgmentType/>
        <PursueDeficiencyIndicator/>
        <RestartIndicator/>
        <FCSaleChangedReasonCode/>
        <PreSaleBorrowerRightToCureEndDate/>
        <JudgmentAmount/>
        <InStateServiceIndicator>1</InStateServiceIndicator>
        <FCStatusType/>
        <FCFileClosedReasonType/>
        <FCSaleBidAmount/>
        <PropertyInspectionTypeCode/>
        <RedemptionPeriodProjectedEndDate/>
        <FinalLawDate/>
        <BKStatusIndicator>1</BKStatusIndicator>
        <AssignedBKAttorneyCode>P000044</AssignedBKAttorneyCode>
        <BKBorrowerIntentToSurrenderPropertyIndicator/>
        <BKCaseNumberID>20-10123</BKCaseNumberID>
        <BKChapterTypeCode>Chapter13</BKChapterTypeCode>
        <BKDistrictCode/>
        <BKDistrictName>BKDistrictName</BKDistrictName>
        <BKFilerType/>
        <BKFilingDate/>
        <BKFilingLastPaidInstallmentDate/>
        <BKFilingANSIStateCode>LA</BKFilingANSIStateCode>
        <BKPostPetitionPlanDate/>
        <BKReferralType>MotionForRelief</BKReferralType>
        <BKPlanAmendedType/>
        <BKPOCBarDate/>
        <BKPostPetitionPaymentAmount/>
        <BKPostPetitionPaymentDueDate/>
        <PropertyValuationMethodType/>
        <PropertyValuationAmount/>
        <PropertyValuationDate/>
        <PaymentChangeNoticeReasonType/>
        <MFRRequestedReasonType/>
        <FilingDispositionType/>
        <TrusteePayAllIndicator/>
        <CramDownIndicator/>
        <CramDownAmount/>
        <PropertyValueAsAssetIndicator/>
        <PropertySalePriceAmount/>
        <LoanDelinquencyEventType/>
        <ServicingTransferorCode/>
        <ServicingTransferorName/>
        <ServicingTransfereeCode/>
        <ServicingTransfereeName/>
        <PropertyCountyANSIName/>
        <AssignedFCAttorneyName>Acme Law</AssignedFCAttorneyName>
        <AssignedBKAttorneyName>Acme Law</AssignedBKAttorneyName>
        <DocumentTypeCode/>
    </Body>
</Content>
```

> Do not include DMRS `Header` or `Footer` nodes. 
> The `<Content>` and `<Body>` node names don't matter, but the element names inside the `<Body>` nodes must exactly match the DMRS specification.
> Empty or `NULL` values should be included in the XML, as demonstrated in the above example.


## Postman Collection

To test API integration via Postman, take a [look at our sample](https://github.com/quandis/fanniemae/blob/main/postman.dra.json).

