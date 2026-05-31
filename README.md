# spring-api-gateway
building an api gateway in java where primary goal is to do routing and configuration based security params

                  
                                                           Client
                                                              |
                                                              v
                                                      Netty Server
                                                              |
                                                        Gateway Engine
                                                              |
                                          ------------------------------------------------
                                          |              Filter Chain                    |
                                          ------------------------------------------------
                                          | Auth Filter                                  |
                                          | Rate Limit Filter                            |
                                          | Request Validation Filter                    |
                                          | Decryption Filter                            |
                                          | Observability Filter                         |
                                          | Routing Filter                               |
                                          | Response Encryption Filter                   |
                                          ------------------------------------------------
                                                              |
                                                       Route Resolver
                                                              |
                                                    Service Discovery
                                                              |
                                               -----------------------------
                                               |             |             |
                                               v             v             v
                                           UserSvc      OrderSvc      PaymentSvc
