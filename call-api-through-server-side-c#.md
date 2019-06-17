   string searchURLWithParam = endPoint + "?email=" + UserId;
                HttpWebRequest request = (HttpWebRequest)HttpWebRequest.Create(searchURLWithParam);
                request.Method = "GET";
                request.ContentType = "application/json";
                request.Headers.Add("Authorization", Authorizationkey);

                //get Response for Our http Request
                using (var response = (HttpWebResponse)request.GetResponse())
                {
                    var responseValue = string.Empty;
                    var returnResponse = string.Empty;
                    if (response.StatusCode != HttpStatusCode.OK)
                    {
                        var message = String.Format("Request failed. Received HTTP {0}", response.StatusCode);
                        throw new ApplicationException(message);
                    }


                    using (var responseStream = response.GetResponseStream())
                    {
                        if (responseStream != null)
                            using (var reader = new StreamReader(responseStream))
                            {
                                responseValue = reader.ReadToEnd();
                                var jss = new JavaScriptSerializer();
                                var dict = jss.Deserialize<Dictionary<string, string>>(responseValue);
                                UserEmailId.Value = dict["response"];
                                // lblEmail.Text= dict["response"];
                            }
                    }


                }
            }
            }
            catch (Exception ex)
            {

                lblErrMsg.Text = ex.Message;
          
            }