CloudFront is a great solution for hosting static websites, but the redirect rules can be confusing for smaller companies who do not have a dedicated development team or software engineer on staff.

https://github.com/user-attachments/assets/04cb886c-552a-44e8-9c08-9196edfbe55e

## Description
I have launched a test site at https://testing.cyberworldbuilders.com/. This is a simple static site in vanilla html with a home page, 2 test pages, a 404 page, and some test images. The infrastructure is a Cloudfront distribution serving these static assets out of an S3 storage bucket. The redirect rules display the content of the 404 page for any routes that don't exist. 

## Summary
Apart from some config that was pretty straightforward, I had to write a Cloudfront function in Node with a bit of conditional logic to ensure the correct behavior. The initial solution that I had found was a redirect statement in simple json, as I was using website config on the bucket to handle the behavior of the site. My app was a React SPA with routing functionality within the app. The preferred way to handle these types of rules is on the distribution itself and not on the bucket. In order to resolve this specific issue, I needed to duplicate their website architecture and rip out all of the S3 config to avoid conflicts with the Cloudfront Function.

## Unexpected Challenges
1. **Cloudfront Node Function**. I thought this sounded overly complex initially, but it does seem to be the preferred way to handle this situation both in the community and in the official AWS docs.
2. **Conficts with S3 Website Config**. Adding the Cloudfront Function and other config causes conflicts with the website config in S3 so you have to rip that out. 
3. **Nuances between a Vanilla Website and a React SPA**. The React router presents a crucial difference between architecture choices on the infrastructure side, so I had to create a mock website to solve this effectively.

## Remaining Work
- I still need to harden the bucket policy. I configured it to allow public traffic and made the permission grants over-privileged for troubleshooting purposes.
- They also need support for 301 redirects as well.

## Steps to Perform Overview
1. Add the custom error responses in the CDN distribution config for 403 and 404 to /404.html
2. Create the Cloudfront Function as specified in the code above.
3. Add the function association in the default cache behavior of the distribution.
4. Disable static website hosting on the bucket. This is redundant and causes conflicts with the hosting provided by the cdn.

## Technical Specification

### CloudFront Distribution

**Terraform Code**
```hcl
resource "aws_cloudfront_distribution" "testing" {
  origin {
    domain_name = aws_s3_bucket.testing.bucket_regional_domain_name
    origin_id = "S3-${aws_s3_bucket.testing.id}"
    origin_access_control_id = aws_cloudfront_origin_access_control.testing.id
  }
  
  enabled = true
  is_ipv6_enabled = true
  default_root_object = "index.html"

  aliases = ["${local.environment}.${var.domain_name}"]

  default_cache_behavior {
    allowed_methods  = ["GET", "HEAD", "OPTIONS"]
    cached_methods   = ["GET", "HEAD"]
    target_origin_id = "S3-${aws_s3_bucket.testing.id}"

    forwarded_values {
      query_string = false
      cookies {
        forward = "none"
      }
    }    

    viewer_protocol_policy = "redirect-to-https"
    min_ttl                = 0
    default_ttl            = 3600
    max_ttl                = 86400

    function_association {
      event_type   = "viewer-request"
      function_arn = aws_cloudfront_function.testing.arn
    }
  }

  custom_error_response {
    error_caching_min_ttl = 10
    error_code            = 403
    response_code         = 404
    response_page_path    = "/404.html"
  }

  custom_error_response {
    error_caching_min_ttl = 10
    error_code            = 404
    response_code         = 404
    response_page_path    = "/404.html"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    acm_certificate_arn = var.certificate_arn
    minimum_protocol_version = "TLSv1.2_2021"
    ssl_support_method = "sni-only"
  }
}
```

**CLI Output**
```sh
aws cloudfront get-distribution --id E7VF**************
```

```json
{
    "ETag": "E7VF**************",
    "Distribution": {
        "Id": "E7VF**************",
        "ARN": "arn:aws:cloudfront::792*********:distribution/E7VF**************",
        "Status": "Deployed",
        "LastModifiedTime": "2024-10-09T06:28:03.206000+00:00",
        "InProgressInvalidationBatches": 0,
        "DomainName": "d34c**********.cloudfront.net",
        "ActiveTrustedSigners": {
            "Enabled": false,
            "Quantity": 0
        },
        "ActiveTrustedKeyGroups": {
            "Enabled": false,
            "Quantity": 0
        },
        "DistributionConfig": {
            "CallerReference": "terraform-20241009054225686500000001",
            "Aliases": {
                "Quantity": 1,
                "Items": [
                    "testing.cyberworldbuilders.com"
                ]
            },
            "DefaultRootObject": "index.html",
            "Origins": {
                "Quantity": 1,
                "Items": [
                    {
                        "Id": "S3-cyber-testing-assets-********",
                        "DomainName": "cyber-testing-assets-********.s3.us-west-1.amazonaws.com",
                        "OriginPath": "",
                        "CustomHeaders": {
                            "Quantity": 0
                        },
                        "S3OriginConfig": {
                            "OriginAccessIdentity": ""
                        },
                        "ConnectionAttempts": 3,
                        "ConnectionTimeout": 10,
                        "OriginShield": {
                            "Enabled": false
                        },
                        "OriginAccessControlId": "E7VF**************"
                    }
                ]
            },
            "OriginGroups": {
                "Quantity": 0
            },
            "DefaultCacheBehavior": {
                "TargetOriginId": "S3-cyber-testing-assets-********",
                "TrustedSigners": {
                    "Enabled": false,
                    "Quantity": 0
                },
                "TrustedKeyGroups": {
                    "Enabled": false,
                    "Quantity": 0
                },
                "ViewerProtocolPolicy": "redirect-to-https",
                "AllowedMethods": {
                    "Quantity": 3,
                    "Items": [
                        "HEAD",
                        "GET",
                        "OPTIONS"
                    ],
                    "CachedMethods": {
                        "Quantity": 2,
                        "Items": [
                            "HEAD",
                            "GET"
                        ]
                    }
                },
                "SmoothStreaming": false,
                "Compress": false,
                "LambdaFunctionAssociations": {
                    "Quantity": 0
                },
                "FunctionAssociations": {
                    "Quantity": 1,
                    "Items": [
                        {
                            "FunctionARN": "arn:aws:cloudfront::792*********:function/cyber-testing-rewrite-uri",
                            "EventType": "viewer-request"
                        }
                    ]
                },
                "FieldLevelEncryptionId": "",
                "ForwardedValues": {
                    "QueryString": false,
                    "Cookies": {
                        "Forward": "none"
                    },
                    "Headers": {
                        "Quantity": 0
                    },
                    "QueryStringCacheKeys": {
                        "Quantity": 0
                    }
                },
                "MinTTL": 0,
                "DefaultTTL": 3600,
                "MaxTTL": 86400
            },
            "CacheBehaviors": {
                "Quantity": 0
            },
            "CustomErrorResponses": {
                "Quantity": 2,
                "Items": [
                    {
                        "ErrorCode": 403,
                        "ResponsePagePath": "/404.html",
                        "ResponseCode": "404",
                        "ErrorCachingMinTTL": 10
                    },
                    {
                        "ErrorCode": 404,
                        "ResponsePagePath": "/404.html",
                        "ResponseCode": "404",
                        "ErrorCachingMinTTL": 10
                    }
                ]
            },
            "Comment": "",
            "Logging": {
                "Enabled": false,
                "IncludeCookies": false,
                "Bucket": "",
                "Prefix": ""
            },
            "PriceClass": "PriceClass_All",
            "Enabled": true,
            "ViewerCertificate": {
                "CloudFrontDefaultCertificate": false,
                "ACMCertificateArn": "arn:aws:acm:us-east-1:792*********:certificate/490f488d-0184-4ddc-8829-************",
                "SSLSupportMethod": "sni-only",
                "MinimumProtocolVersion": "TLSv1.2_2021",
                "Certificate": "arn:aws:acm:us-east-1:792*********:certificate/490f488d-0184-4ddc-8829-************",
                "CertificateSource": "acm"
            },
            "Restrictions": {
                "GeoRestriction": {
                    "RestrictionType": "none",
                    "Quantity": 0
                }
            },
            "WebACLId": "",
            "HttpVersion": "http2",
            "IsIPV6Enabled": true,
            "ContinuousDeploymentPolicyId": "",
            "Staging": false
        },
        "AliasICPRecordals": [
            {
                "CNAME": "testing.cyberworldbuilders.com",
                "ICPRecordalStatus": "APPROVED"
            }
        ]
    }
}


```

## Error Pages

![image](https://github.com/user-attachments/assets/0c2bb6fb-7ddf-4031-984a-6f00638ebe29)

### Mapping a custom error response for 403.

![image](https://github.com/user-attachments/assets/bd296584-f869-4273-a530-ab24a16f5aab)

### Mapping a custom error response for 404.

![image](https://github.com/user-attachments/assets/790b83a8-7aa3-47ac-9ef0-d6d1449930f4)

## Redirect Behavior

### Adding a Function

![image](https://github.com/user-attachments/assets/bc69e129-be22-404d-bef0-1a2f517c1e7b)
![image](https://github.com/user-attachments/assets/cb9994e9-df4a-48e1-b22c-ca98fe972bb7)

## Updating the 301 redirect
```node
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  
  // Add a custom header for debugging
  if (!request.headers['x-debug']) {
    request.headers['x-debug'] = {value: 'Function executed'};
  }

  // Log the incoming URI
  console.log('Incoming URI:', uri);
  
  // 301 redirect from page 2 to page 1
  if (uri === '/page2' || uri === '/page2.html') {
    console.log('Redirecting from page 2 to page 1');
    return {
      statusCode: 301,
      statusDescription: 'Moved Permanently',
      headers: {
        'location': { value: '/page1.html' }
      }
    };
  }
  
  // If the URI is the root, serve index.html
  if (uri === '/') {
    console.log('Serving index.html');
    request.uri = '/index.html';
  }
  // If the URI doesn't have a file extension, append .html
  else if (!uri.includes('.')) {
    console.log('Appending .html to URI');
    request.uri = uri + '.html';
  }
  
  console.log('Final URI:', request.uri);
  
  return request;
}
```

https://github.com/jaylong255/cyberworld-site/pull/73#discussion_r1795598614

https://github.com/jaylong255/cyberworld-site/pull/73/files/1c6c8afa02600c88132e0fbedee5fdc27e84999e

## Greetings from Biomechanical Human-raptor AWS Chimera Support 
![image](https://github.com/user-attachments/assets/be261f9c-b0cc-4138-b6b4-d4c519f51228)