# tnglib Documentation


## Modules

[General](tnglib-documentation##tnglibgeneral-module)
[Functions](tnglib-documentation##tnglibfunctions-module)
[Services](tnglib-documentation##tnglibservices-module)
[SLAs](tnglib-documentation##tnglibslas-module)
[Policies](tnglib-documentation##tnglibpolicies-module)
[Slices](tnglib-documentation##tnglibslices-module)
[Requests](tnglib-documentation##tnglibrequests-module)
[Packages](tnglib-documentation##tnglibpackages-module)

## Submodules

## tnglib.general module


#### tnglib.env.get_sp_path()
Get the configured SP url.


* **Returns**

    the SP url.



#### tnglib.env.set_sp_path(new_base_path)
Set the path were the SP can be reached.


* **Parameters**

    **new_base_path** – SP url


## tnglib.functions module


#### tnglib.functions.get_function_descriptor(function_descriptor_uuid)
Returns info on a specific function descriptor.


* **Parameters**

    **function_descriptor_uuid** – uuid of the vnfd.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing the vnfd.



#### tnglib.functions.get_function_descriptors()
Returns info on all available function descriptors.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a descriptor.



#### tnglib.functions.get_function_instance(function_instance_uuid)
Returns info on a specific function instance.


* **Parameters**

    **function_instance_uuid** – uuid of the vnfr.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing a vnfr.



#### tnglib.functions.get_function_instances()
Returns info on all available function instances.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a vnfr.


## tnglib.general module


#### tnglib.general.sp_health_check()
Check if SP is reachable.


* **Returns**

    bool.


## tnglib.packages module


#### tnglib.packages.get_package(package_uuid)
Returns info on a specific package.


* **Parameters**

    **package_uuid** – the uuid of the package



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing a package descriptor.



#### tnglib.packages.get_packages()
Returns info on all available packages.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a package descriptor.



#### tnglib.packages.remove_all_packages()
Removes all packages from the catalogue.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of
    uuids of packages that were removed.



#### tnglib.packages.remove_package(package_uuid)
Removes one package from the catalogue.


* **Parameters**

    **package_uuid** – uuid of the package



* **Returns**

    A list. [0] is a bool with the result. [1] is a string 
    with either the uuid or an error message.



#### tnglib.packages.upload_package(pkg_path)
Uploads a package from file.


* **Parameters**

    **pkg_path** – relative path to the package that needs uploading



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the uploaded package, or an error message.


## tnglib.policies module


#### tnglib.policies.attach_policy(policy_uuid, service_uuid, sla_uuid)
Attaches a policy to a service and SLA.


* **Parameters**

    * **policy_uuid** – uuid of a policy descriptor.

    * **service_uuid** – uuid of a network service.

    * **sla_uuid** – uuid of an SLA.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string indicating
    the result.



#### tnglib.policies.create_policy(path)
Uploads a policy descriptor.


* **Parameters**

    **path** – relative path where policy descriptor is stored.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the uploaded policy descriptor.



#### tnglib.policies.delete_policy(policy_uuid)
Deletes a policy descriptor.


* **Parameters**

    **policy_uuid** – uuid of a policy descriptor.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the terminated policy descriptor.



#### tnglib.policies.get_policies()
Returns info on all available policiy descriptors.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a policy descriptor.



#### tnglib.policies.get_policy(policy_uuid)
Returns info on a specific policy descriptor.


* **Parameters**

    **policy_uuid** – uuid of a policy descriptor.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containg a policy descriptor.


## tnglib.requests module


#### tnglib.requests.get_request(request_uuid)
Returns info on a specific request.


* **Parameters**

    **request_uuid** – A string. The uuid of the request.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary
    containing the request.



#### tnglib.requests.get_requests()
Returns info on all requests.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of
    dictionaries, each containing a request.



#### tnglib.requests.service_instantiate(service_uuid, sla_uuid=None)
Makes a request to instantiate a service.


* **Parameters**

    * **service_uuid** – A string. The uuid of the service.

    * **sla_uuid** – A string (Default value = None). The uuid of the SLA.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the instantiated service.



#### tnglib.requests.service_terminate(instance_uuid)
Makes a request to terminate a service.


* **Parameters**

    **instance_uuid** – A string. The uuid of the instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the terminated instance.


## tnglib.services module


#### tnglib.services.get_service_descriptor(service_descriptor_uuid)
Returns info on a specific service descriptor.


* **Parameters**

    **service_descriptor_uuid** – uuid of the nsd.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing an nsd.



#### tnglib.services.get_service_descriptors()
Returns info on all available service descriptors.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains an nsd.



#### tnglib.services.get_service_instance(service_instance_uuid)
Returns info on a specific service instance.


* **Parameters**

    **service_instance_uuid** – uid of nsr.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing an nsr.



#### tnglib.services.get_service_instances()
Returns info on all available service instances.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains an nsr.


## tnglib.slas module


#### tnglib.slas.create_sla_template(templateName, nsd_uuid, expireDate, guaranteeId)
Generates an initial SLA template.


* **Parameters**

    * **templateName** – name for the SLA template.

    * **nsd_uuid** – uuid of the network service.

    * **expireDate** – DD/MM/YYYY expiration date.

    * **guaranteeId** – id of the SLA guarantee.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the created SLA template.



#### tnglib.slas.delete_sla_template(sla_template_uuid)
Deletes an SLA template.


* **Parameters**

    **sla_template_uuid** – uuid of an SLA template.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the terminated SLA.



#### tnglib.slas.get_agreements(nsi_uuid=None)
Returns info on all available SLA agreements.


* **Parameters**

    **nsi_uuid** – (Default value = None) uuid of a service instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictonaries. Each dictionary contains an SLA agreement.



#### tnglib.slas.get_detailed_agreement(sla_uuid, nsi_uuid)
Returns info on a specific Agreement.


* **Parameters**

    * **sla_uuid** – uuid of an SLA template.

    * **nsi_uuid** – uuid of a service instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing details on a single SLA agreement.



#### tnglib.slas.get_sla_guarantees()
Returns info on all available SLA guarantees.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains an SLA guarantee.



#### tnglib.slas.get_sla_template(sla_uuid)
Returns info on all available SLA templates.


* **Parameters**

    **sla_uuid** – uuid of an SLA template.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containg an SLA template.



#### tnglib.slas.get_sla_templates()
Returns info on all available SLA templates.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains an SLA template.



#### tnglib.slas.get_violations(nsi_uuid=None)
Returns info on all SLA violations.


* **Parameters**

    **nsi_uuid** – (Default value = None) uuid of a service instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    SLA violations associated to a service instance.



#### tnglib.slas.get_violations_per_nsi_sla(sla_uuid, nsi_uuid)
Returns the vaiolations for a specific SLA.


* **Parameters**

    * **sla_uuid** – uuid of SLA template.

    * **nsi_uuid** – uuid of network service instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    SLA violations associated to a service instance and an SLA 
    template.


## tnglib.slices module


#### tnglib.slices.create_slice_template(path)
Creates a slice template.


* **Parameters**

    **path** – relative path to where the slice template is stored.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the uploaded slice template, or an error message.



#### tnglib.slices.delete_slice_template(slice_template_uuid)
Deletes a specific slice template.


* **Parameters**

    **slice_template_uuid** – uuid of a slice template.



* **Returns**

    A list. [0] is a bool with the result. [1] is a string containing
    the uuid of the removed slice template.



#### tnglib.slices.get_slice_instance(slice_instance_uuid)
Returns info on a specific slice instance.


* **Parameters**

    **slice_instance_uuid** – uuid of a slice instance.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing a slice instance record.



#### tnglib.slices.get_slice_instances()
Returns info on all slice instances.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a slice instance record.



#### tnglib.slices.get_slice_template(slice_template_uuid)
Returns info on a specific slice template.


* **Parameters**

    **slice_template_uuid** – uuid of a slice template.



* **Returns**

    A list. [0] is a bool with the result. [1] is a dictionary 
    containing a slice template.



#### tnglib.slices.get_slice_templates()
Returns info on all available slice templates.


* **Returns**

    A list. [0] is a bool with the result. [1] is a list of 
    dictionaries. Each dictionary contains a slice template.
