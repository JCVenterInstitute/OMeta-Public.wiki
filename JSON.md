The JSON export management page allows an administrator to set-up and schedule predefined jobs to export data in JSON format.  JSON is a lightweight data-interchange format that can either be used for data integration in other applications or as a simple data export.  The JSON exporter allows users to select a project and the fields from project or sample metadata for export.

* Update **json.file.path** value on your properties file that should point to your json settings file. Json settings file syntax should look like below;

>fileName.0=  
>projectNames.0=  
>attributes.0=  
>screenAttributes.0=  
>sorting.0=  
>filePath.0=  
>domain.0=  

**fileName:** Name of the json file to be generated.  
**projectNames:** Project names on OMETA to be exported.  
**attributes:** Data based on attribute names to be exported.  
**screenAttributes:** Limit attribute names if you want to filter data later.  
**sorting:** Sorting algorithm.  
**filePath:** Exact path that json file will be generated to.  
**domain:**  Domain name for the generated file.

> Use **comma(,)** for multiple values.
> Increase number for different files. (eg. fileName.1=test // projectNames.1=Test_Project1,Test_Project2 //...)

JsonProducer is scheduled to run 7 AM (server time) every morning. You can edit [JsonProducerBean](https://github.com/JCVenterInstitute/OMeta-Public/blob/master/main/src/java/org/jcvi/ometa/stateless_session_bean/JsonProducerBean.java) to update scheduler time.

You can also generate Json files through **Admin** > **Json Management** > **Generate JSON**. It can be also triggered through [json_producer.sh](CLI#json_producersh)



