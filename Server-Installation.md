## Rails

Customize config/environments/production.rb

```ruby
require "uri"
# replace [root url] with the fully qualified URL to app root
Ddr::Auth.sso_logout_url += URI.encode_www_form_component("?returnto=[root url]")
```

Update config/local_env.yml

```yml
# replace [contact email] with appropriate email address; e.g., repository-help@duke.edu 
CONTACT_EMAIL: [contact email]
# replace [help url] with URL for help link; e.g., http://library.duke.edu/about/depts/repositoryservices/ddr
HELP_URL: [help url]
```
 
## Solr

Update solrconfig.xml for instance of Solr that will be accessed to add workflow state to list of fields returned by 'permissions' requestHandler; e.g.,
```
 <requestHandler name="permissions" class="solr.SearchHandler" >
    <lst name="defaults">
      <str name="facet">off</str>
      <str name="echoParams">all</str>
      <str name="rows">1</str>
      <str name="q">{!raw f=id v=$id}</str> <!-- use id=666 instead of q=id:666 -->
      <str name="fl">
        id,
        access_ssim,
        discover_access_group_ssim,discover_access_person_ssim,
        read_access_group_ssim,read_access_person_ssim,
        edit_access_group_ssim,edit_access_person_ssim,
        depositor_ti,
        embargo_release_date_dtsi
        inheritable_access_ssim,
        inheritable_discover_access_group_ssim,inheritable_discover_access_person_ssim,
        inheritable_read_access_group_ssim,inheritable_read_access_person_ssim,
        inheritable_edit_access_group_ssim,inheritable_edit_access_person_ssim,
        inheritable_embargo_release_date_dtsi,
        workflow_state_ssi
      </str>
    </lst>
  </requestHandler>
```
