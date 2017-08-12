So long, the following calls tend to fail miserably or have no use :

* **iommu_request_dm_for_dev**  
  Cannot work as it tries to allocate an IOMMU_DOMAIN_IDENTITY,
  which is the only domain refused by Rockchip IOMMU alloc_domain.
  Exynos IOMMU seem to have the same behaviour too.  
  So the code will send back a -ENOMEM at some point and the domain
  requested won't be allocated, and won't be returned.
* **iommu_group_get_for_dev**  
  Works, nice and all, but won't lead us very far.  
  You can get the IOMMU group through the Device BUS anyway it seems.
* **iommu_get_domain_for_dev**  
  Returns NULL every single time, because the IOMMU group associated
  to devices on Rockchip systems do not have any domain set up.  
  Forcing a domain to such IOMMU group generate hang ups and crashes.

