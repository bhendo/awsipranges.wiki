package awsipranges

    import "github.com/bhendo/awsipranges"

Package awsipranges provides simple parsing and searching capabilities
for AWS's ip-ranges.json.

TYPES

    type AWSIPRanges struct {
        SyncToken  string
        CreateDate string
        Prefixes   []Prefix
    }
AWSIPRanges contains two strings, SyncToken and CreateDate, and a slice
of Prefixes.

    type Prefix struct {
        IP_Prefix string
        Region    string
        Service   string
    }
Prefix contains three strings; IP_Prefix, Region, and Service.

    func New(client *http.Client) (*AWSIPRanges, error)
New requests the latest IP Ranges from AWS using client. It returns a
struct containing parsed json and any error encountered.

    func (a *AWSIPRanges) PrefixesByRegion(r string) ([]string, error)
PrefixesByRegion operates on an AWSIPRanges to search for all prefixes in region r. It returns a
slice of strings containing the prefix for each match.

    func (a *AWSIPRanges) PrefixesByRegionAndService(r, s string) ([]string, error)
PrefixesByRegion operates on an AWSIPRanges to search for all prefixes in region r and for service
s. It returns a slice of strings containing the prefix for each match.

    func (a *AWSIPRanges) PrefixesByService(s string) ([]string, error)
PrefixesByService operates on an AWSIPRanges to search for all prefixes for service s. It returns a
slice of strings containing the prefix for each match.
