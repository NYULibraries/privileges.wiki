The Privileges Guide offers a standard Ruby on Rails RESTful JSON search and view API.

__Example of patron permission API__

Gets the permissions associated with a certain patron status.

    /patrons/71.json
    /patrons/71-nyu-alumni.json

Both give the following JSON output with basic information:

    {
        "patron_status_permissions": null,
        "sublibrary": null,
        "patron_status": {
            "code": "nyu_ag_noaleph_alumni",
            "created_at": "2009-09-07T01:16:35Z",
            "description": "NYU Alumni with a valid NYU Alumni membership card are entitled to 3 free visits to Bobst Library. For expanded access privileges, alumni may join the <a href=\"http://library.nyu.edu/alumni/friends.html\">Friends of Bobst Program</a>. ",
            "from_aleph": false,
            "id": 71,
            "id_type": "Pass issued by Bobst Library Privileges Office",
            "keywords": "alumni, nyu graduate, alum, former student, graduated",
            "original_text": null,
            "under_header": "NYU",
            "updated_at": "2012-10-08T21:43:07Z",
            "visible": true,
            "web_text": "NYU Alumni"
        }
    }

Adding a sublibrary will give you the permissions:

    /patrons/71.json?sublibrary_code=BOBST

With output:

    {
        "patron_status_permissions": [
            {
                "created_at": "2009-09-07T01:20:22Z",
                "from_aleph": false,
                "id": 15494,
                "patron_status_code": "nyu_ag_noaleph_alumni",
                "permission_value_id": 46,
                "permission_value_web_text": "Full access to Bobst Stacks. Access to Bobst LL1 and LL2 limited to 7 a.m. to 1 a.m.",
                "permission_web_text": "Library Access",
                "sublibrary_code": "BOBST",
                "updated_at": "2009-09-07T01:20:22Z",
                "visible": true
            },
            {
                "created_at": "2009-09-18T16:35:30Z",
                "from_aleph": false,
                "id": 16258,
                "patron_status_code": "nyu_ag_noaleph_alumni",
                "permission_value_id": 92,
                "permission_value_web_text": "need text.",
                "permission_web_text": "E-access",
                "sublibrary_code": "BOBST",
                "updated_at": "2009-09-18T16:35:30Z",
                "visible": true
            },
            {
                "created_at": "2009-09-07T01:20:32Z",
                "from_aleph": false,
                "id": 15495,
                "patron_status_code": "nyu_ag_noaleph_alumni",
                "permission_value_id": 53,
                "permission_value_web_text": "No borrowing privileges",
                "permission_web_text": "Borrowing privileges",
                "sublibrary_code": "BOBST",
                "updated_at": "2009-09-07T01:20:32Z",
                "visible": true
            },
            {
                "created_at": "2009-09-18T16:35:39Z",
                "from_aleph": false,
                "id": 16259,
                "patron_status_code": "nyu_ag_noaleph_alumni",
                "permission_value_id": 61,
                "permission_value_web_text": "Not eligible for interlibrary loan services. Request interlibrary loans at public library or affliliated institution.",
                "permission_web_text": "Interlibrary loans",
                "sublibrary_code": "BOBST",
                "updated_at": "2009-09-18T16:35:39Z",
                "visible": true
            }
        ],
        "sublibrary": {
            "code": "BOBST",
            "created_at": "2009-08-14T18:11:58Z",
            "from_aleph": true,
            "id": 14,
            "original_text": "NYU Bobst",
            "under_header": "NYU Bobst Library",
            "updated_at": "2012-10-22T17:55:08Z",
            "visible": true,
            "web_text": "<a href=\"http://library.nyu.edu/\">NYU Bobst</a>"
        },
        "patron_status": {
            "code": "nyu_ag_noaleph_alumni",
            "created_at": "2009-09-07T01:16:35Z",
            "description": "NYU Alumni with a valid NYU Alumni membership card are entitled to 3 free visits to Bobst Library. For expanded access privileges, alumni may join the <a href=\"http://library.nyu.edu/alumni/friends.html\">Friends of Bobst Program</a>. ",
            "from_aleph": false,
            "id": 71,
            "id_type": "Pass issued by Bobst Library Privileges Office",
            "keywords": "alumni, nyu graduate, alum, former student, graduated",
            "original_text": null,
            "under_header": "NYU",
            "updated_at": "2012-10-08T21:43:07Z",
            "visible": true,
            "web_text": "NYU Alumni"
        }
    }

Which can be parsed for web text anywhere the API is implemented.

__Example of patron statuses API__

The following GET will retrieve all patron statuses listed for printing:

    /patrons.json

Adding a `sublibrary_code=` param to the querystring will return a JSON representation of all patron statuses with access to the specified sublibrary.
